Design a system that can coach employees problem solving skills such as 5 whys, Fishbone and DMAIC in the specific domain such as soap manufacturing.

- The application should present the user with a manufacturing problem with a detailed scenario and specific metrics
- Information on the problem can be used from files stored in the vectordb
- The problem needs to be generated using the chosen LLM and information from the vectordb
- User should be prompted to choose which problem solving method they wish to use (5 whys, fish bone, DMAIC)
- User should attempt to solve the problem using a chatbot.
  - Example: if the user selects 5 whys, the user should ask the question and the chatbot should answer them in the correct context.
- Chatbot should identify when the root cause of the problem is found
- User should then derive a possible solution for the problem
- A report should than be created and emailed
