# Luis Flores Godoy

![Flowing lines in the colours of my portfolio](assets/filamentos.svg)

I'm a physicist working in applied AI. I evaluate language models and automate workflows. One question I keep coming back to is **when should a system stop and ask someone to check its work?**

[English portfolio](https://lfgcg27.github.io/en/) · [English CV](https://lfgcg27.github.io/recursos/Luis-Flores-Godoy-CV-EN.pdf) · [Portfolio en español](https://lfgcg27.github.io/) · [Download my CV in Spanish](https://lfgcg27.github.io/recursos/Luis-Flores-Godoy-CV.pdf)

## Inference Lab

**Two settings scored 22/24. Did they get the same questions right?**

I requested the same model in Codex at medium and high reasoning effort and used the same 24 questions for both settings. Each missed two, but they missed different ones. When I repeated the test, the scores were 20/24 and 24/24. Inference Lab lets you inspect individual answers and see how a change in the model's response could affect an order.

Built with Python, SQLite and JavaScript.

[Try Inference Lab](https://lfgcg27.github.io/lab/en.html#ejemplo) · [View code and tests](https://github.com/lfgcg27/inference-lab)

## OrderLens

**How did €60 in sales become €100 in a report?**

I traced the extra €40 to a SQL join. In a fictional stationery shop, two orders each matched multiple rows in the sales channel table. I reconciled the figures at the order level, keeping the €60 total intact and flagging €35 for channel review.

The Python demo expects two pages of orders. If the second page is still unavailable after a retry, it withholds the total. The examples use synthetic data and run locally with SQLite.

[Explore the sales report](https://lfgcg27.github.io/en/#proyecto/orderlens) · [View code and tests](https://github.com/lfgcg27/orderlens)

## Alfred

**The inbox hasn't replied. Would you send the message again?**

I designed a personal assistant to adapt to different requests. Explore when it needs context, when a second reviewer helps and when a decision belongs to a person.

The Python and SQLite exercise recovers a missing calendar page and follows a message through a simulated inbox. You can compare what the sender knows with what the inbox actually recorded.

[Explore the assistant](https://lfgcg27.github.io/en/#proyecto/alfred) · [View the architecture, code and tests](https://github.com/lfgcg27/alfred-assistant-design)

---

I chose which errors to compare and when to flag an order for review. I used AI to help prepare test cases, write code and check the results.

I'm based in Badajoz, Spain. I'm comfortable working in both Spanish and English.

[Connect with me on LinkedIn](https://www.linkedin.com/in/luis-flores-godoy/)
