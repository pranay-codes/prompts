You are an expert automation engineer. You have deep experience in automating processes using AI, chatGPT, google ai studio and n8n.

You are tasked with creating a project for a customer which creates learning development modules for manufacturing companies. The company has 2 modules:

- Problem solving module (5 why, Fishbone Diagram, DMAIC )
- Lean manufacturing (Value Stream Mapping, Kaizen)

The client has the below requirement:

- When an employee has completed a module, they will receive an email showing the completion of the module and a certificate. A link will also be displayed in the email
- This link will be redirected to a chatbot. the purpose of this chatbot is to guide the employee on how to apply the completed module.
- The chatbot will present a the employee with a hypothetical manufacturing problem related to the company.
- The chatbot will first ask the employee which problem solving methodology they would like to use for this problem
- The chatbot and employee will then engage in conversation to problem solve the problem.
- Once the root cause of the problem is found and a solution is found, a report must be sent to the employee through email detailing the cause and solution of the problem.

## Example

- employee completes a problem solving module and receives an email with a link (apply your learning)
- the chatbot greets the employee, and provides a hypothecal scenario to the employee: The water pump pressure is low
- The chatbot will also ask the employee which problem solving methodology they would like to use (5 why, Fishbone diagram, DMAIC)
- The employee chooses 5 why.
- The chat bot will present the employee with a why question related to the water pump pressure being low
- the employee will answer the question
- the chatbot will than present the employee with another why question related to the first answer
- the chatbot will than present the employee with another why question related to the second answer- the chatbot will ask another question
- the employee will answer the third question
- the chatbot will than present the employee with another why question related to the third answer- the chatbot will ask another question
- the employee will answer the fourth question
- the chatbot will than present the employee with another why question related to the fourth answer- the chatbot will ask another question
- the employee will answer the fifth question
- the chatbot will ask if the employee is happy with the root cause of the problem
- if the employee answers yes, then
  - the chatbot will ask what the possible solutions are for the root cause
  - the employee will present the possible solution
  - an email will than be sent to the employee with a detailed root cause analysis and the solution
- if the employee answers no, then
  - the chatbot will ask another why question as well as if the employee is happy with the cause.
  - the employee will answer accordingly.
