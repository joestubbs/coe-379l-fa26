Final Presentation and Q&A: Guidelines and Recommendations 
===========================================================

Each group will sign up for a time to present their project and participate in the Q&A session. As 
mentioned in the `Final Project assignment <../assignments/final.html>`_, each time slot will be 30 
minutes in length, with 10 minutes for your presentation followed by 20 minutes Q&A. Here is a list 
of guidelines and recommendations for preparing for the session. 

Basic Mechanics of the Q&A Session 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

* You should commit your project assets (code, results, etc.) to your project git repository before the 
  Q&A session. Your project assets **do not** need to be in final form, but you should commit what you have. 
  We will reference sections of the assets (e.g., particular code blocks, data results) as part of 
  the questions we ask. 

* Your presentation must be **no more than 10 minutes**, and we will monitor the time and stop the presentation 
  at the 10 minute mark to ensure we have 20 minutes for the Q&A portion. 

* During the Q&A, the instructors will take turns asking students a question. Each question will be directed to 
  a single student, and only that student may answer the question. 

* The instructors may ask the student some follow up questions to clarify their answer or check their understanding. 
  Again, only the original student may answer the follow up question. 

* It is OK for you to try and answer the question even if you are not completely sure of the answer. Just state, 
  "I am not sure, but I think the answer is...". This is preferred to not giving an answer at all. If some parts 
  of your answer are correct and some are not correct, the instructors will follow up to see if they can guide you 
  to the correct answer. 

* Once a question has been answered, the instructors will ask a question to the next student and the process repeats. 
  Each student in group will have the opportunity to answer one or more questions. 

* Every member of the group gets the same grade for the final. In other words, if some students answer question in 
  such a way that causes a point deduction, the entire group's grade is reduced by the same amount. 

Types of Questions to be Prepared For 
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
We will focus our questions on topics and techniques covered in class. Where possible, we will look for specific 
overlaps in the those topics with your project. We ultimately want to test your understanding of the course topics 
and your project's design and implementation. 

We will focus on concepts and ideas, not Language syntax or trivial implementation details. We do want to make sure 
you understand the system you have built though. 

Some Example Questions 
^^^^^^^^^^^^^^^^^^^^^^
As mentioned above, we will attempt to ask questions that connect concepts from the course to your project. 
The questions below do not relate to any specific project, but hopefully they are suggestive of the types of 
connections we will attempt to make. 

AI Models, Transformers and LLMs 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* What task does LLM perform in your project, and why do you choose an LLM for it?
* How does your project leverage the "OpenAI compatible" specification? What software engineering value, in terms of 
  decoupling, modularity, etc. does it provide?
* Describe an approach to writing tests that exercise one or more functions in your application that leverage LLMs. 
  Is your approach deterministic? 
* What kinds of information associated with your application are out of the training distribution for any LLM?

RAG and Agentic Applications 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Walk us through your project's RAG implementation starting from user's query to the final answer. 
* What guarantees can you provide using structured JSON? What about Pydantic? Provide examples from your project. 
* Describe the basic architecture of the bounded agentic loop. 
* Provide an example of a tools in your application and describe the design and implementation you chose for it. 


Lean 
~~~~~
* What is the Curry-Howard correspondence? How are you leveraging it in your project? 
* What makes Lean a good tool for formal verification? Provide a concrete example from your project.
* Explain some of the different ways your project makes use of the types `Prop` and `Bool`. 
* In Lean, how would you define a product type? A sum type? Give some examples from your project. 
* How do we model errors in a pure functional programming language? Again, give examples from your project. 

Neurosymbolic Architectures 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
* Walk us through one request from start to finish. What components of the RAG and/or agentic proposals get 
  verified? What formal guarantees are you able to establish?
* Describe the specification, verification and executable Lean components of your architecture. 
  Which of these components relate to Python components in the architecture? Describe how they are related.
* Describe the mechanism you are using to allow Python and Lean to interact. What failures are possible and 
  how do you handle them?   
    
