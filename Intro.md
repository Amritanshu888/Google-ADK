## Agent Development Kit
Agent Development Kit (ADK) is a flexible and modular framework for developing and deploying AI agents. While optimized for Gemini and the Google ecosystem, ADK is model-agnostic, deployment-agnostic, and is built for compatibility with other frameworks.
ADK was designed to make agent development feel more like software development, to make it easier for developers to create, deploy, and orchestrate agentic architectures that range from simple tasks to complex workflows.
- To get started(for python): pip install google-adk

- This ADK is a framework and we can use it for the agents(AI Agents) development, that means this kind of agents can use different different tools to give to different different response and we not only create a single agents instead of this we also create the multi-agent system that means lets say one agents can interact with another agent, i.e. let's say i m having a route agents that can also interact with different different sub-agents to perform a specific task ---> So this type of integration we can perform with this ADK framework.

- In the google ADK interface u can do token streaming which will basically stream ur output and u also have a "+" button to create a New Session, it will create a new chat session. For each session there will be a session id.
- Many other things will be there in the interface like Events, State, Artifacts, Sessions, Eval.
- To get the previous sessions u can click on the "Sessions", so u will get the previous sessions with the session id.

## Architecture of the Agent
- I will be having multiple agents, where there will be a "Root Agent" and root agent is connected with a tool called "get_weather" so this tool what i can do it can give u the weather information either u can do hard-coded weather information, either u can use some real time weather api to fetch the informations(real time weather informations) we can access it through different different API. Real Time weather information API.
- Then we will be using some sub_agents like greeting_agent and farewell_agent so these agents are also connected with a tool lets say greeting agents i have written a custom tool here(Custom Greeting Tool) ---> In this case i will be writing something like "Say Hello" here u can use any kinds of tool.
- U can also create some other agents like 'Greeting Agent', 'Writing Agent', 'Hosting Agent', 'Web Scrapping Agent' any kinds of agent u can develop the code logic will be different but at the end concept will remain same.
- Another agent: Farewell Agent this farewell agent i will also connect with the tool here i will have a tool called "goodbye".
- Here we have only 2 sub_agents but u can create and use as many sub_agents as u want.
- All these sub-agents are connected to the root_agent, whenever user will give questions ur root_agent will decide which agent it needs to call.

## Note
- Folder structure should be maintained the way it is otherwise there will be a issue.
- Also mentioned in documentation of google adk.
- To setup ADK framework u have to use pip package manager.

- Creating Virtual Environments: conda create -n adkagent python=3.11 -y  ---> Command for creating virtual environment
- conda activate adkagent ---> Activating the virtual environment
- pip install -r requirements.txt ---> Installing the requirements