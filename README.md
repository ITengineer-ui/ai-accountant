[Русская версия](README.ru.md)

# ai-accountant — an accounting assistant that answers from the ledger, not from memory

A chat assistant for a company's accounting questions — *what does this customer owe us, what
was the bank turnover in February, why doesn't the bank balance match?* — built around three
ideas:

1. **Numbers come from the ledger or not at all.** The model can only look things up through
   read-only ledger tools. After it answers, every significant number in the answer must appear in
   a tool result (or the question), or be the sum or difference of two such figures quoted in the
   same answer (a net movement is fine, a made-up balance is not); anything else is flagged:
   `⚠ Not found in the ledger data: 1234567.89`.
2. **Reconciliation is deterministic.** Matching a bank statement against the books is an
   algorithm, not a prompt: same signed amount, within a date window, best date + counterparty-name
   similarity first, each side used once. What remains is the to-do list — *in the bank but not
   booked* and *booked but not in the bank* — with the net difference.
3. **It learns, but only what a person approves.** A nightly reviewer picks dialogue turns worth
   learning from (empty or evasive answers, "no data", answers the user corrected), asks a model for
   one method-level lesson each ("for supplier debts use account 2000"), and stores them as
   **pending**. Only approved lessons enter the prompt — a bad lesson can't silently poison the assistant.

![Live answers grounded in the ledger, and a deterministic bank reconciliation](docs/ai-accountant.png)

*Live answers grounded in the ledger, and a deterministic bank reconciliation.*

## Source code

🔒 The source code is closed. This page describes what the product does.
To see it at work, buy it or have it adapted to your business, [open an issue](https://github.com/ITengineer-ui/ai-accountant/issues/new).

(c) 2026 ITengineer-ui. All rights reserved.
