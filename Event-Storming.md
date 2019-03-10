
:::::EVENT STORMING::::::
					
Reading Time :  4 minutes

Event storming drives greater understanding and productivity by simplifying the approach and including multiple levels of stakeholders in the business. With the help of sticky notes and a willing group, you can reveal your business processes more efficiently and enjoyably.



ADVANTAGES OF EVENT STORMING


FAST: The event storming approach reduces the time it takes to create a comprehensive business domain model. What used to take weeks can be accomplished in hours during a single workshop.

STRAIGHTFORWARD: Rather than using complex UML, event storming breaks the process down into simple terms that both technical and non-technical stakeholders can understand.

ENGAGING: One of the goals of event storming is to make modeling fun. It is a hands-on approach to domain modeling that invites each person to participate and interact. Besides being more enjoyable, event storming also results in more valuable insights as participants more readily engage in the process and offer their suggestions and expertise.

EFFECTIVE: Event storming is not data modeling. Instead, it results in a fully behavioral model that can be quickly implemented and validated. For the best outcomes, teams should combine event storming with implementation oriented toward domain-driven design.







STEPS OF EVENT STORMING

1. INVITE THE RIGHT PEOPLE------------------------

Unlike traditional modeling processes that often rely on a small group or an individual developer to map out data, behavior, and objects, event storming depends on a larger group (at least six to eight people) to workshop the domain model together.

For event storming to be successful, you need the right people to participate.

Who are the right people?

According to Brandolini, they are the people who know the right questions to ask and the ones who have the answers. This group will likely be a mixture of stakeholders representing user experience, business, architecture, development, and IT.

2. PROVIDE UNLIMITED MODELING SPACE------------------------

The beauty of the workshop approach is its simplicity. The goal is to get on paper (usually color-coded sticky notes) each significant event and process in one big map. To do this, you will need a large modeling space that allows your team to continue building on the process as questions and ideas arise without being limited in scope by the physical workspace.

Traditionally, this approach has been applied with sticky notes on a wall. 

By focusing on the task at hand, stakeholders can work out the processes in an agile way without getting bogged down in complicated language and complex mapping structures.

3. EXPLORE THE BUSINESS DOMAIN------------------------

Now for the meat-and-potatoes part of the workshop. Together the group explores the business domain to unveil a comprehensive process. There are three main components of the event storming model: domain events, commands, and aggregates.







THREE MAIN COMPONENTS OF THE EVENT STORMING MODEL: DOMAIN EVENTS, COMMANDS, AND AGGREGATES.


IDENTIFY DOMAIN EVENTS____________________________

The first step is to begin identifying events. Events are “things that happen” in a process or system. Important events trigger reactions, so understanding the causal event can help you understand how the system operates and why. Keep in mind that events are always noted in the past tense.

To mark an event on your timeline, use an orange sticky note (or whatever color code you’ve agreed on). 



CONNECT DOMAIN EVENTS TO COMMANDS____________________________

With your events outlined, you can begin to evaluate each event for its causes and consequences. In other words, ask yourself what triggered this event (e.g., users, other events, or external systems).

The trigger or cause of the event is noted as a command. Commands are traditionally documented on blue sticky notes in the present tense and often represent user interactions with the system (e.g., “Submit a purchase order”). However, your team may want to document commands as both user and system actions.



CONNECT EVENTS TO REACTIONS____________________________

The other side of the event process is what happens as a result of the event. These are called reactions.

Reactions are the necessary actions or results following an event and are noted in the present tense. For example, an event-reaction process flow might state, “When a new account is created, we will send a confirmation email.”

Together, commands, reactions, and events will successfully map out the complete cause-and-effect processes of the system.
