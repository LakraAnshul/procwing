# Designing Mira’s collections workspace

Open **ProcWing.html** in a browser. The prototype runs offline and saves decisions in the current browser. A fresh private browsing window starts the walkthrough from the original snapshot.

## The decision that shaped the home screen

Mira can delegate reading every reply. She still owns the consequences of chasing a customer who has paid, accepting the wrong invoice split, or overlooking a dispute. Her first screen therefore answers two questions side by side. The decision queue shows where she can help. The activity feed shows what the agent has already done. Selecting a monetary total opens the records behind it.

## Research translated into the design

| Finding from desk research | Design decision | Example Mira can try |
| --- | --- | --- |
| Collections coordinators need assigned activities alongside customer balances and aging. [Dynamics 365 collections workspace](https://learn.microsoft.com/en-us/dynamics365/finance/accounts-receivable/collectionsworkspace) | Give Mira a short morning queue. Keep invoice-level detail one click deeper. | Open the damaged-delivery decision directly from **Daily overview**. |
| A receipt can apply to multiple ledger entries, with a separate amount for each. The reviewer needs to see whether the application balances. [Business Central payment application](https://learn.microsoft.com/en-gb/dynamics365/business-central/receivables-how-apply-sales-transactions-manually) | Keep the original bank narration visible while Mira edits cash, TDS and customer advance. Require the cash allocation to balance before confirmation. | Change a Trident allocation by ₹1. The remaining cash and confirmation control update immediately. |
| A person supervising AI needs an explanation tied to the specific decision. [Microsoft HAX explanation guidance](https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-why-the-system-did-what-it-did/) | Show customer wording, references and amounts beside the agent’s interpretation. Use precise reasons for uncertainty. | Compare Ganga’s claimed payment date with the statement date. Compare Sharma’s vague reply with the explicit promise on its other invoice. |
| Feedback works best when people know what will change and can adjust their preferences. [Google PAIR feedback and control](https://pair.withgoogle.com/guidebook-v2/chapter/feedback-controls/) | Ask explicitly whether to remember the payer mapping. Expose its scope and origin, with pause, resume and forget controls. | Confirm Trident with **Remember this narration** selected. Inspect the new entry in **Agent memory**. |

Dark navigation anchors the workspace. The paper wing identifies the morning brief, and the activity feed uses the same icons as the underlying workflows. Status labels carry meaning alongside colour. Indian digit grouping stays consistent across summaries, receipts and invoices so Mira can compare the same amount in each context.

## A five-minute walkthrough

1. **Start the day.** Open yesterday’s changes. The three 21 December credits are visible with their references and allocation states. Return to **Overview** for the four prioritised decisions.
2. **Resolve the Trident receipt.** Open **Allocate the Trident payment**. The customer mentions three invoices. INV-133 (₹35,950) and INV-134 (₹1,31,660) together explain the ₹1,67,610 credit. Confirm the proposed split, then inspect Trident’s position. INV-132 still has ₹5,84,590 outstanding.
3. **Compare three kinds of cash application.** Ganga’s ₹40,670 cash plus ₹830 TDS closes INV-119. Nilgiri’s ₹2,00,000 leaves ₹1,70,900 on INV-121. To explore an advance, open the Deccan credit, set invoice cash to zero and hold ₹20,000 as a customer advance. Verify the remittance intent before making that choice in practice.
4. **Handle a reply.** Read Kaveri’s damaged-coil complaint. Keep it on hold while the delivery evidence is checked. Open Sharma’s “along with the other one” reply and queue a clarification. A paid claim opens the customer’s payment evidence for review.
5. **Configure outreach.** Edit the playbook’s days, tone or steps. Start a follow-up by invoice, customer or a selected group. Review the actual recipients and invoice list. Open an active invoice to edit its sequence.
6. **Inspect the agent.** Pause the saved narration mapping. Open **Ask ProcWing** and try a next-week question, an open dispute, a broken promise, a customer position, yesterday’s changes or today’s priorities. Next week’s answer distinguishes invoice due dates from customer commitments.

## Scenario assumptions and validation

- The workbook supplies the 43 invoices, 41 replies and 18 bank entries. The separate bank CSV describes another sample statement. Combining them would risk counting the same receipt twice. The follow-up defaults use the supplied playbook’s steps on days 0, 3 and 7.
- The scenario takes place on 22 December 2026. Mira’s name follows the requested spelling. The initial Patel and Rajdhani matches, prior memory, activity times and priority order are illustrative workflow states. The workbook supplies no reply timestamps or prior-day ledger snapshot. The change summary uses dated bank entries and the scenario’s activity trail.
- Agent answers and suggestions run locally against the sample records. Follow-ups and accounting decisions are simulated. A date without a year or month requires a scenario assumption. Relative promises without a message timestamp remain uncertain.
- Desk research informed the interaction design. A useful next evaluation would ask an AR executive to explain Trident’s remaining balance, identify the date conflict in the Ganga case and predict what pausing a memory changes. Those tasks would test comprehension as well as completion.
