# Can we make it? An order promise agent

Sales often says yes to a customer before checking with the plant. The plant finds out later that the line is booked or materials are short, and pays for it in overtime, rushed changeovers and late deliveries to other customers.

This project is an agent that checks the plant before anyone promises a date. Type a request like "Can we do 50,000 mango 1 L by Friday?" and it:

1. Reads the request into quantity, product, size and due date
2. Checks the week's schedule on the line
3. Works out the line time needed from line speed
4. Checks caps and labels, and moves the start date if a supplier order is needed
5. Tests every slot in the run order and picks the best fit
6. Confirms no other customer goes late
7. Gives a clear answer: yes, yes with conditions, a partial offer, or no
8. Waits for a planner to approve before drafting the reply to sales

**[Live demo](https://chinmayyhere-debug.github.io/line-loss-study/can-we-make-it/)**

## How it's built

* One self contained HTML page, no build step and no server
* The planning logic (scheduling, changeover times, materials check, slot search, partial order search) is plain JavaScript and runs in the browser
* Sample data: a fictional juice plant with six booked orders, line speeds of 18,000 bottles an hour on 500 mL and 10,000 on 1 L, changeovers of 0.5 to 2.5 hours, and a 2 day supplier lead time

## Where AI fits

In this demo, reading the request and writing the reply use simple rules, so it works for anyone without an API key. In a production version, a language model would act as the agent's brain: it would read any request, decide which checks to run and in what order, ask follow up questions when something is unclear, and write the reply. The checks stay as reliable code tools, so the numbers are always exact, and a planner approves every answer.

## Author

Chinmay Parmar, built for an Operations Consultant application. All customers, orders and stock figures are made up.
