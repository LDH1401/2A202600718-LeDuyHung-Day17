# Bonus Design — Vietnamese CSKH Agent Data Pipeline

## Problem

I want to design a data pipeline for a Vietnamese customer-support chatbot used
by an e-commerce company. The chatbot answers questions about returns,
warranty, shipping, payment status, and product policies. The hard part is that
the data is messy: policy documents are written in Vietnamese with diacritics,
some old PDFs are scanned, order data changes every few minutes, and customer
feedback arrives as free text. The product goal is not only to answer questions
today, but also to improve the agent over time from production traces without
poisoning the evaluation set.

The main constraints are: low operating cost, no training on private customer
PII, clear failure handling, and reproducible offline evaluation. The system
does not need millisecond latency for every internal pipeline step, but the
serving feature values used by the model must match what would have been known
at the time of the conversation.

## Architecture Sketch

```text
              +-------------------+
              |  Policy PDFs/MD   |
              +---------+---------+
                        |
                        v
              parse -> clean -> chunk
                        |
          +-------------+--------------+
          |                            |
          v                            v
   vector index                 knowledge graph
   simple lookup                multi-hop policy facts

 orders/payments/events
          |
          v
 Bronze raw events -> quality gate -> Silver typed/deduped -> Gold features
                                      |
                                      v
                           point-in-time feature history

 chatbot traces + feedback
          |
          v
 Bronze spans -> trace summary -> eval golden set
                          \-> preference pairs -> decontamination -> DPO/SFT data
```

## 1. Data Sources And Shape

The pipeline has three source families. First, structured order/payment data
comes from the production database and event logs. Second, unstructured policy
knowledge comes from Markdown pages, PDFs, and sometimes scanned Vietnamese
documents. Third, agent traces contain user prompts, retrieved chunks, tool
calls, generated answers, latency, token count, outcome, and feedback.

Decision: keep all raw inputs in a Bronze layer before cleaning. The tradeoff is
storage cost versus debuggability. Storing Bronze costs more, but it lets the
team replay a pipeline after a parser bug, schema drift, or a bad prompt filter.
For Vietnamese PDFs, this matters because OCR can silently drop diacritics or
split table columns incorrectly. If only cleaned data is kept, there is no easy
way to prove whether the loss came from the source file or from our pipeline.

## 2. Batch Or Streaming

I would use a hybrid design. Orders and payment events should be near-real-time
because customers ask "where is my order?" and stale information damages trust.
Policy documents can be batch processed nightly because return rules and
warranty rules change less often. Agent traces can be streamed into Bronze but
curated into eval and training datasets daily.

The tradeoff is operational complexity versus freshness. A pure streaming
architecture gives low latency for everything, but it is harder to backfill and
more expensive to operate. A pure nightly batch pipeline is simpler, but it
would answer order-status questions using stale data. The hybrid design spends
streaming complexity only where freshness changes user experience.

## 3. Quality Contracts

Before data reaches the model, I would validate order IDs, user IDs, timestamps,
status enums, amount ranges, document language, OCR confidence, and whether PII
fields are redacted. Bad records should go to quarantine, not crash the whole
run. The support team and data owner should be alerted when quarantine rates
spike, because that usually means upstream schema drift or a broken OCR/parser.

The tradeoff is strictness versus availability. If the gate rejects too much,
the model loses useful data and support quality drops. If the gate is too loose,
the model may train on corrupted facts or private customer data. I would make
PII and timestamp checks strict, but make document-quality checks graded: low
OCR confidence is quarantined for review, while minor formatting noise can pass
with a warning.

## 4. RAG Or Knowledge Graph

I would use both vector RAG and a small knowledge graph. Vector retrieval is good
for direct lookup questions like "Chính sách đổi trả widget là gì?" because the
answer usually lives in one paragraph. A knowledge graph is better for multi-hop
questions like "Sản phẩm thuộc nhóm phụ kiện thì gửi trả ở kho nào?" where one
fact maps product to category and another maps category to warehouse.

The tradeoff is recall and simplicity versus precision on connected facts.
Vector RAG is cheaper to build and easier to refresh, but it can retrieve only
half of a multi-hop chain. A graph requires entity resolution, relation
extraction, and review, but it reduces relation mistakes such as confusing
warranty with returnability. For Vietnamese data, entity normalization is
important: "phụ kiện", "nhóm phụ kiện", and "accessory" may refer to the same
node.

## 5. Flywheel And Decontamination

The product should emit one trace per chatbot turn. Each trace should include
the user prompt, retrieved evidence, tool calls, answer, model status, feedback,
latency, and error type. Successful reviewed answers can become an eval golden
set. Pairs of good and bad answers to the same prompt can become DPO preference
pairs.

The tradeoff is learning speed versus evaluation honesty. If every successful
conversation is immediately used for training, the model improves quickly, but
the offline eval can become contaminated. I would reserve a held-out split for
evaluation, normalize prompts, and remove any training pair whose prompt matches
or strongly overlaps eval prompts. Exact matching is not enough in Vietnamese
because users can paraphrase the same question with small word changes, so the
production design should add n-gram or embedding-similarity decontamination.

## 6. Train/Serve Parity

Features such as `lifetime_spend`, number of late deliveries, refund count, or
VIP tier must be joined point-in-time. If the model is trained on a June 1
conversation with a refund count computed on June 5, it sees the future. Offline
metrics look better, but the served model cannot access that value during the
real June 1 conversation.

The tradeoff is implementation effort versus trust in metrics. A naive latest
join is simpler and often passes unit tests, but it creates silent leakage. An
ASOF join or feature history table requires more careful timestamps, but it
makes offline evaluation believable.

## Rejected Alternative

I reject the design where all documents are chunked into one vector store and
all chatbot traces are appended directly into a fine-tuning file. It is cheaper
at first, but it fails on three important boundaries: it cannot reliably answer
multi-hop policy questions, it has no quarantine path for bad OCR or PII, and it
can train on the same prompts used for evaluation. That design would produce a
demo quickly, but its metrics would not be trustworthy.

## Operating Cost And Failure Semantics

To control cost, I would re-embed only changed chunks using content hashes,
batch low-priority document processing nightly, and keep expensive human review
for quarantined or high-impact examples. Pipeline runs must be idempotent:
replaying the same event ID should not double count orders, and rerunning a
dataset build should overwrite derived JSONL files from Bronze instead of
appending duplicates. This is especially important when support incidents
require backfills after a policy correction.
