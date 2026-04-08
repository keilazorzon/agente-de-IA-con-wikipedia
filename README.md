AI Agent with Wikipedia Tool (n8n)
-----------------------------------------------------------------------------------------------------------------------------
What this project does

This workflow creates an AI-powered chat agent in n8n that can:

Receive user messages via a chat trigger
Process them using an OpenAI language model
Maintain short-term conversation memory
Automatically query Wikipedia when factual or biographical information is needed

The agent decides when to use the Wikipedia tool and returns a clear, human-readable response.
-----------------------------------------------------------------------------------------------------------------------------
Why this is useful

By default, AI models rely only on their training data. This means:

Information may be outdated
Responses may lack specific or detailed facts

This workflow solves that by giving the agent access to an external knowledge source (Wikipedia). As a result:

Answers are more accurate and grounded in real data
The agent can handle biographical and factual queries better
It becomes more practical for real-world use cases
-----------------------------------------------------------------------------------------------------------------------------
Main challenge I faced

The main difficulty I encountered was understanding how AI tools work inside n8n agents.

Specifically:

I didn’t fully understand how tools are connected to the agent
I struggled to find the correct node to use as a tool
I initially couldn’t identify which block would allow the agent to fetch external information

Once I discovered and properly connected the Wikipedia tool node, everything started to make sense and the agent behaved as expected.