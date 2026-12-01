Extensions and Generalizations: Verified State Transitions
==========================================================

In the previous two lectures, we introduced the Verified Checker pattern, a concrete implementation of the 
reference monitor architecture that leverages a light-weight kernel, implemented in Lean, to ensure 
an answer or proposal adhere to certain rules. We then saw how to apply this to both the FormalLitQA and Lab Agent 
software systems. 

In both cases, however, there was a key simplification: we did not concern ourselves with the extent to which 
the AI-proposed actions modified application state. In fact, in the case of FormalLitQA, no state was modified, while in the 
case of Lab Agent, we simply ignored it. 

In this module, we consider actions that could involve state changes and how that impacts our approach to providing 
formal guarantees. We introduce a pattern for "verified state transitions", which ultimately is a modest extension 
of the verified checker pattern, but one that has interesting implications for real-world applications. We'll illustrate 
the technique in a hypothetical tool-calling application that must adhere to some computational quota for certain tools. 

By the end of this module, students should be able to: 

* Understand the basic challenges that state changes present to verification and how the verified checker pattern 
  alone is not sufficient. 
* Understand the basic pattern for formally verifying safe state transitions using a verified Lean program and 
  transactions.
* Apply the pattern to an agentic tool calling application with a fixed compute budget.  

Motivation: Safe State Transitions
----------------------------------

So far, we have considered how to verify rules of a software system that do not involve modifications to the application's 
state. For example, in the FormalLitQA setting, we implemented checks to ensure rules about the evidence (i.e., chunks)
required to make certain types of claims in a reply to a question. The verification of a particular answer did not depend 
on any (changing) application state. In other words, we could verify a given answer at any point in time, and the result 
(allowed or denied) would be the same. 

But what happens when the system needs to make a change to the application's state and our rules about what is considered 
an allowable action depends on the state of the application? For example, suppose we have a bounded agentic application 
that can call computational tools. Some of the tools are expensive to run because they require high-end GPUs. Therefore, 
we want to implement a rule that says our application can make only a certain amount of calls to these expensive tools. 

To make this concrete, we'll assume the application has implemented a "tool calling budget" where each execution 
of a tool costs some compute units and the application has a limit of total units it can spend. For example, let's 
suppose the limit is 1,000 compute units. Now, suppose the application has been running and has so far spent 
750 of the 1,000 units, leaving just 250 remaining. If the agent requests a tool call costing 300 units, the proposal 
should be rejected, while a tool call costing 250 or less can be approved. 

On the surface, it may seem like our verified checker pattern would apply here. The Lean verifier could accept a 
proposal for a tool call, and then a trusted current budget and tool call cost schedule, look up the tool call cost 
in the schedule and apply that to the current balance. If the amount exceeded the remaining budget, Lean could reject 
the proposal, and otherwise, it could approve it. 

However, there is an important difference here. The time between when the tool call is proposed and when it is executed 
could be significant. In fact, it could be large enough that another tool call executes *after* the proposal is approved 
but *before* the call is made. 

This perhaps can be illustrated best by considering a multi-threaded version of the application. Both thread 1 and thread 
2 are running at the same time with the same budget limit of 1,000 units and current spend of 750 units (meaning, 250 
are remaining for all tool calls). The model in thread 1 proposes a tool call costing 250 units, and similarly, the 
model in thread 2 proposes a tool call costing 250 units. If the order of events is as follows: 

1. Thread 1: AI model proposes tool call costing 250 units 
2. Thread 2: AI model proposes tool call costing 250 units 
3. Thread 1: Submits tool call proposal to checker
4. Checker approves thread 1's proposal, as there is enough budget remaining
5. Thread 2: Submits tool call proposal to checker
6. Checker approves thread 2's proposal, as there is still enough budget remaining (thread 1's tool call execution hasn't happened yet)
7. Thread 1: executes tool call, depleting the remaining budget. 
8. Thread 2: executes tool call, resulting in exceeding the allowed compute budget. 

Of course, both individual checks at steps 4 and 6 were correct! The problem is that neither approval 
included a guarantee about the state of the budget at the moment the application actually executed the tool. 

Verified State Transitions 
--------------------------

How can we modify our approach to make it so that examples like the one above are not allowed to occur? 
Instead of just verifying the proposal, the idea is to verify not just the proposal, but the proposal 
together with the resulting state change. In other words, we are going to approve or deny an entire 
*state transition*, from an initial state to a resulting state. As we will see, there will be a couple of 
different implementation options or variants, but in all cases, the basic idea will be the same. 

Our architecture will look roughly as follows: 

.. figure:: ./images/verified_state_transitions_arch.jpg
    :width: 800px
    :align: center


The key point is that retrieving the state, checking the proposal and the computing of the next state, 
and updating the final state, all execute within the same transaction as the application code updating the 
state. 

We'll proceed in much the same way as before, staring with the new Lean types. 

Lean Types 
^^^^^^^^^^

As in the previous examples, we'll begin by modelling the application types in Lean. We'll first define a type 
to represent a specific budget state at a given time in our application: 

.. code-block:: lean 

  structure BudgetState where
    budget : Nat 
    spent : Nat  -- current amount spent
    deriving ToJson, FromJson, Repr

Here, ``budget`` represents the total allowable amount of compute we can spend --- like, 1,000 units in our 
examples above. We're using ``Nat`` because we assume we have whole-number compute units. Then, ``spent`` is the 
amount the application (or thread, etc.) has currently spent. For example, it could br 750 units, like in the 
example above. 

We can construct a ``BudgetState`` object easily enough -- it's just a product type that required two values, for 
example: 

.. code-block:: lean 

  def initial : BudgetState :=
    { budget := 1000, spent := 750 }


We also need to model a *proposal*. A proposal in this case could be modeled with a single term, the 
*cost* associated with a proposed tool call. We'll model it that way: 

.. code-block:: lean 

  structure Proposal where
    cost : Nat


Now, at this point in the previous examples, we moved onto defining a specification of what we 
considered a *valid* proposal.

Here though, we need something different. Instead of defining what constitutes a valid proposal, 
we will instead model what a valid proposal would do to a given state. In other words, we will define 
a function that accepts both a proposal and a current state, and, in the case of a valid proposal,  
returns state that the application should transition to. 

The first attempt at a signature might look something like this: 

.. code-block:: lean 

    def transition (s : BudgetState) (p : Proposal) : BudgetState

However, there is an issue. Suppose the proposal, ``p``, is *not* valid. What ``BudgetState`` 
object should we return? If the returned ``BudgetState`` object is supposed to represent a valid 
new state after applying the proposal, there is no correct ``BudgetState`` term we can return. 

Instead, we should modify the signature to return an ``Option BudgetState``. The idea is that our 
function will return a ``BudgetState`` exactly when ``p`` is valid; otherwise, it will return a ``none``. 
The signature becomes: 

.. code-block:: lean 

    def transition? (s : BudgetState) (p : Proposal) : Option BudgetState

Here, we are using a ``?`` in the function name as is customary for functions that could fail or 
otherwise return different types. 


How should we implement the body? We need to check if the cost associated with the proposal, ``p``, 
would exceed the total budget. If it would, we return a ``none``, and otherwise, we return a new 
``BudgetState`` with the proposal's cost added to the ``spent``. That can be accomplished with a 
single ``if`` -- ``else``.

.. code-block:: 

  def transition? (s : BudgetState) (p : Proposal) : Option BudgetState :=
    if s.spent + p.cost ≤ s.budget then
        some { s with spent := s.spent + p.cost }
    else
        none

Note by the way that ``transition?`` is a computable function. That will be important, as it will 
form a core part of the application. We can see some examples. What term does each return? 

.. code-block:: lean 

    def prop1 : Proposal := { cost := 300 }
    #eval transition? initial 

    def prop2 : Proposal := { cost := 200 }
    #eval transition? initial prop2


Specification 
^^^^^^^^^^^^^^
We now have the pieces we need to define the specification, that is, the rule that we want our application 
to adhere to. The core idea here is that, instead of trying to define what makes a proposal valid, we will 
define what it means for a *state* to be valid. And that is actually pretty straight-forward: a state is 
valid as long as its ``spent`` is less than the total budget. 

We'll use the same approach we have in the previous examples: our specification will be a function that 
returns a ``Prop``, allowing us to reason mathematically about it. 

.. code-block:: lean 

  def Invariant (s : BudgetState) : Prop :=
    s.spent ≤ s.budget

This says that a ``BudgetState``, ``s``, is valid if its spent amount is less than or equal to the total budget 
amount. That's exactly the rules we want to capture. 

We use the name ``Invariant`` because it is something we want to *always* be true, that is, something that 
is true of *every* application state. 

Verification 
^^^^^^^^^^^^
Finally, we'd like to prove that our specification holds, that is, that ``Invariant`` is true of every 
possible state our application could enter. To do this, we will make the key assumption that every 
state transition occurs as the result of passing an existing state through our transition function. 

In other words, the theorem we want to prove is the following: if ``s`` is some state, ``p`` is 
some proposal, and ``transition s p`` is some new state, ``s'``, then ``s'`` is a valid state, that is, 
``Invariant s'`` is true. 


.. code-block:: lean 

  theorem transition_preserves_invariant (s s' : BudgetState) (p : Proposal)
    (h : transition? s p = some s') : Invariant s' := by sorry 


A Basic Python Implementation
-----------------------------

How would we actually do this in Python? Possibly the simplest approach is to use a database transaction, like 
what is available in an SQL database. For instance, one could use SQLite like so: 

.. code-block:: python 

    def reserve_budget(db, account_id, cost):
        db.execute("BEGIN IMMEDIATE")      # 0. starts a new sqlite transaction 

        try:                               
            row = db.execute(              # 1. first, read the current state 
                """
                SELECT budget, spent
                FROM budgets
                WHERE id = ?
                """,
                (account_id,),
            ).fetchone()
                                 
            if row is None:
                raise ValueError("Unknown budget account")
                                        
            budget, spent = row
                                           
                                           
            new_state = call_lean(        # 2. calls our lean transition? function using stdio
                {"budget": budget, "spent": spent},
                cost,
            )
                                           
            if new_state is None:         # 3. if we got none, the proposal was invalid
                db.execute("ROLLBACK")
                return False
                                           
            result = db.execute(          # 4. otherwise, update with the new spent value
                """
                UPDATE budgets
                SET spent = ?
                WHERE id = ?
                """,
                (new_state["spent"], account_id),
            )

            if result.rowcount != 1:
                raise RuntimeError("Budget update failed")
                                              
            db.execute("COMMIT")          # 5. commit the transaction 
            return True

        except BaseException:
            if db.in_transaction:
                db.execute("ROLLBACK")
            raise