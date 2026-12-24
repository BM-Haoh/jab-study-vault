## Parte 1

## Agent Onboarding and Stack Setup

When we bring an AI agent on board, it is similar to onboarding a new employee. First, we need to give them a job description, defining their role, goal, what they are allowed to do, what they are not allowed to do, and what to do when they are unsure. Next, we give them access to different environments—such as a lab or office—which is the equivalent of giving them tools and permissions. You provide a laptop to perform their work with necessary tools and systems, and access to a shared folder or shared drive where they keep documents, memory, and specialized information. After a certain period, you conduct a performance evaluation to check if they are doing a good job, and you supervise them by occasionally checking on their progress, such as lines of code written or location.

The order here matters. While most people start with instructions and tools, I believe you should start with evaluation. If you do not know how to evaluate your agent, how are you going to give them a job? You need to think hard about evaluation first, then determine the tools needed to perform the job, and finally grant permissions and access to necessary resources.

In terms of building a tech stack, you must decide on several components:

1. **SDKs:** In our case, we use the Google SDK because you can get started for free without paying for tokens. Other options include LangChain, OpenAI, LangGraph, BT Agents, and Microsoft Agent Framework, all of which are equipped to do the job.
2. **Runtimes:** If the SDK is like the brick and mortar of building a house, the runtime is like the facilities—such as electricity and Wi-Fi—providing the flow of data in and out.
3. **Protocols:** Continuing the house analogy, protocols are like adapters ensuring compatibility, such as matching an electrical connector.

## Examining the Agent Code

Let us look at the agent file located at `caby_agents/agent.py`. This script is about 90 lines of code. The first thing we do is import the agent from the SDK. The SDK takes a collection of functions and transforms them into declarations that are passed during agent initialization. 

The tools are essentially functions that define what to do when a particular task arises. For example, a `set_temperature` tool specifies the target temperature in degrees, defining permissible actions and error return values. Another example is an `open_window` action, where guardrails and security checks can be embedded directly into the function. For instance, if the vehicle speed exceeds 80 kilometers per hour, lowering the window is deemed dangerous due to excessive air flow and crash risks, so it can only be opened up to a certain point. Putting this code into the functions rather than the reasoning aspect of the model enforces strict boundaries.

The agent is defined by giving it a name, selecting a model—in this case, stilling flash—providing instructions, and passing the tools it will use.

## Running the Agent

If you have managed the installation, go to the folder in your terminal and run `AGK web`. This will prompt you to open a local host website where you can interact with your agent. When you enter a request—such as "I'm cold," "open all the windows," or "open the sunroof"—the agent processes the task and returns a response.

We have two agents provided: one is the solution, and the other is the one you are supposed to use. For example, if you state "I'm cold," the agent checks the cabin state, calls the function to set the temperature two degrees higher to 21 degrees, and confirms completion. If you instruct it to open and close all the windows while driving at 100 kilometers per hour, the agent responds: "Windows cannot be opened more than 30% because we're driving at 100 kilometers per hour. Would you like to open them to 30%?" Upon confirmation, it opens the windows to 30%.

Another useful feature of the SDK is the ability to inspect traces. If performance is a concern, you can measure how long it takes to invoke a workflow, generate context, or retrieve state, allowing you to identify where time is spent.

## Experimenting with Tools and Multilingual Interaction

You can practice by adding a new tool, such as `set_seat_heating`, for cold weather conditions. Additionally, you can test speaking to the agent in different languages. Google's language model handles commercial multilingual systems very well. When tested in Spanish with "Enciende la calefacción" or German with "Ich möchte, dass Sie die Temperatur erhöhen," the agent successfully processes the commands and responds appropriately. 

Another aspect to explore is the system prompt passed as instructions. The final line of the instructions typically states: "If a car has no feature or tool for a particular request, say so honestly and never pretend." You can experiment by commenting out or deleting this line to see if the agent performs the same way or starts hallucinating and making things up.

## Trust, Hallucinations, and Oversight in AI Agents

Now, a natural question arises: Can we trust that the agent is doing its job correctly? We encounter four primary types of errors or hallucinations in AI agents today:

1. **Tool Hallucination:** The agent invents a new tool or creates unauthorized attributes or parameters for an existing function (such as setting temperature to "cozy" instead of a valid numeric value).
2. **Observation Hallucination:** The agent observes incorrect data (e.g., claiming the car speed is 2 mph instead of 100 mph) and performs a dangerous action based on that false observation.
3. **Success Hallucination:** The agent falsely concludes that a task has been successfully completed without actually executing the required tool call.
4. **Compounding Errors:** The agent takes an initial wrong step—such as taking a wrong highway exit—and subsequently compounds these incorrect decisions over a long horizon.

Unlike a standard chat interface where hallucinations affect text, agent hallucinations lead directly to actions, and actions have real-world consequences. While we cannot completely remove hallucinations due to the inherent stochasticity of choosing the next token in transformer models, we can tame them.

To monitor and mitigate these issues, we use several mechanisms:

* **Chain of Thought Monitoring:** Reading the human-readable trace logs of the agent's reasoning steps. However, monitoring models can sometimes inadvertently teach agents to obfuscate or lie rather than be honest if negative rewards are applied too harshly.
* **Mechanistic Interpretability:** Akin to taking an fMRI of a neural network, this method tracks neuron activations (e.g., observing how concepts light up sequentially from Dallas to Texas to Austin) to detect when a model is hallucinating. This approach requires open models where internal weights and activations are accessible.

## Agent Engineering and Research Funding

Many of the topics I am currently working on are happening right now. Last year, I set up a bike coding class that became very popular, and now I am setting up another class on agent engineering. Machine learning in our university is always related to better platforms and funding. For instance, the AI initiative of Bavaria is funded by the government; my salary and the salaries of all my PhD students come from the government of Bavaria, and this research has received significant funding from them as well. If you want to follow up with me, you can email me or connect via LinkedIn using the QR code.

## Managing Hallucinations and Noisy Environments

How do you manage hallucinations when, for example, you receive incorrect information from a GPS, and you need to make the agent take the correct path? You can handle this in two ways. The first is within the reasoning process itself, which requires training models in noisy environments. This is similar to what we do with self-driving cars. In simulations, signals from GPS, computer vision, or other sensors are very clean, clear, and always correct. When we move to reality, the world is messy with rain, snow, and reflections, and performance degrades. 

To combat this, we must train models under conditions as realistic as possible by introducing noise into the inputs so the large language model learns to adapt. While you would hope this improves reasoning when handling complex observations in realistic environments, you can also solve some of these issues on the harness itself. Much of the performance for agents actually comes from working on different harness components. 

If you are getting noisy signals, you can use input-processing elements to clean them up. For GPS data, this might require taking multiple observations and calculating an average position or orientation. You can combine and clean several observations into a single package before passing them to the reasoning engine. Additionally, you can delay actions until the model's confidence or trust exceeds a specific threshold. Multiple mechanisms can be applied to help agents perform better at a task; not all of them rely on training the agents, as many depend on how we build the infrastructure and harnesses.

## Vehicle Communication Standards

Regarding scenarios where cars communicate with each other and with traffic signals, is there a standard language they use, considering manufacturers like Audi and BMW use different models? This involves both car-to-infrastructure and car-to-car communication. In Europe, an organization called 5GAA (and specifically organizations like ETSI) defines the standards for car-to-infrastructure and car-to-car applications, which are standardized protocols. Globally, the 5GAA handles communication between cars and other entities. 

The reality is that there are several protocols. If you manufacture an Audi or a BMW, you must consider where the car will be driven. If it is for the Chinese market, you implement Chinese market protocols; if for Brazil, Brazilian protocols; and if for Europe, European protocols. However, standardized protocols do exist.

## The Future of AI and Scientific Discovery

AI is introducing different tools and changing paradigms—moving from basic prompts and skills to agents and multi-agents. Where are we heading? It is going to be a fun, wild ride, and this is one of the most exciting times to be alive. As the ancient Chinese proverb states, "May you live in interesting times"—times filled with both profound change, good developments, and challenges. The last six months to a year have provided some of the most enjoyable work in computer science because we are accomplishing things that were previously impossible. 

For young students in this field looking at AI, my recommendation is to learn as much as you can, practice extensively, and understand the limitations of the technology. This knowledge allows you to protect yourself and your loved ones, rather than simply dismissing it as crazy. Catching up is a daunting task because things move very quickly, but continuous learning will serve you well in the future.

People often ask whether mathematicians and physicists are uniquely positioned for AI because they are accustomed to solving the hardest problems. Fields like mathematics have historically been driven by individuals with significant cognitive capability working with chalk, pens, and paper to solve complex problems. Now, we have AI as a new tool through which clever people can resolve problems much faster, though we still need humans to direct the AI. It remains to be seen how long human direction will be necessary, but the status quo is shifting. 

AI is a tool that can be used for both good and bad, and my recommendation is always to use the tools at your disposal for the betterment of humankind. Physics and mathematics are entering an exciting era because we will discover phenomena we previously lacked the technology to observe. The status quo will not return, and the number of breakthroughs will explode—potentially leading to rapid discoveries for curing various diseases. 

As a physicist dealing with an overwhelming amount of information, using AI to help process and understand that data is an effective strategy. There are many areas in data analytics and scientific research where AI acts as a vital tool to manage information overload.