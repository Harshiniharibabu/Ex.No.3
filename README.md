# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### DATE:   5/12/2026                                                                         
### REGISTER NUMBER : 212225040119
### Aim: To write the prompts for these following prompt types and evaluate that using any one method 1. Straightforward Prompts, 2. Tabular Format Prompting 3.Preceding Question Prompting and 4. Missing Word Prompting

### Explanation - Any one use case from Unit 5 and generate the report for that with the unit 2 Prompt type
Procedure:
1.	Straightforward Prompts:
    - •	"Define photosynthesis in one sentence."
    - 	"List three advantages of electric vehicles."

 3.	Tabular Format Prompting:
     •	"Compare and contrast AC and DC current in a table."
     •	"Provide a table listing five programming languages, their paradigms, and one use case each."
3. Preceding Question Prompting:
    •	"Why is climate change a global concern? Explain how greenhouse gases contribute to global warming."
    •	"How do vaccines work? Describe the process of immunization in simple terms."
4. Missing Word Prompting:
   •	"The capital of France is ____."
  •	"In photosynthesis, plants absorb sunlight to produce ____."
### Straightforward Prompting
Definition:

Straightforward prompting is a technique in which a direct and clear instruction is given to an AI tool to generate the required response.

**Prompt**

```text
Act as a customer support chatbot for NovaStore.

A customer reports that their laptop is not turning on.

Provide simple troubleshooting steps in a friendly
and conversational tone.
```


Expected Output:


Chat GPT:Hello! I'm happy to help you with your laptop issue.

Please try these steps:
1. Check whether the laptop charger is connected properly.
2. Make sure the power socket is working.
3. Check whether the charging indicator is turned on.
4. Disconnect external devices and try restarting the laptop.
If the laptop still does not turn on, please contact our customer support team for further assistance.

Copilot: Hi! I'm sorry your laptop isn't turning on. Let's try a few quick things:

Make sure the charger is plugged in securely.
Try a different power outlet if available.
Press and hold the power button for 10–15 seconds, then try turning it on again.
Check for any lights, sounds, or fan activity.
If the battery is removable, remove it, reconnect the charger, and try powering on.

If the laptop still doesn't turn on, it may need further hardware inspection or repair.


Purpose: To provide a direct and clear solution to the customer's problem through a simple instruction.

### Tabular Format Prompting
Definition:

Tabular format prompting instructs the AI tool to present information in a structured table with rows and columns.

**Prompt**
```text
Act as a customer support chatbot.

A customer reports that their laptop is overheating.

Create a table showing four possible causes,
simple checks, and suggested solutions.

Use simple language and a friendly tone.
```


Expected Output:

Chat GPT:

| Possible Cause | Simple Check | Suggested Solution |
|---|---|---|
| Blocked air vents | Check whether air vents are covered. | Keep the vents clear. |
| Too many applications | Check running applications. | Close unnecessary applications. |
| Hot environment | Check the room temperature. | Use the laptop in a cool place. |
| Dust accumulation | Check for visible dust near vents. | Clean the exterior vents carefully. |



Copilot:

 Laptop Overheating - Troubleshooting Guide

| Possible Cause | Simple Check | Suggested Solution |
|---------------|-------------|-------------------|
| Dust blocking air vents | Check if the vents look dusty or blocked | Clean the vents gently with compressed air |
| Too many programs running | Laptop feels slow and the fan is very loud | Close unused apps and restart the laptop |
| Using the laptop on soft surfaces | Check if the laptop is on a bed, pillow, or blanket | Place it on a hard, flat surface for better airflow |
| Faulty or overworked cooling fan | Listen for unusual fan noise or no fan sound at all | Have the fan inspected or replaced by a technician |


Purpose: To organize customer problems, possible causes, and solutions in a clear and easy-to-understand table.

###  Missing Word Prompting

Definition
Missing Word Prompting is a technique in which blanks are provided in a sentence, and the AI tool fills them with suitable words based on the given context.

 
**Prompt**

```text
Act as a customer support chatbot.

Complete the following sentences related to customer support:

1. If a laptop is not turning on, check the power ______.
2. If a mobile phone is not charging, check the charging ______.
3. Customers can track their orders using the ______ number.
4. A damaged product can be reported to customer ______.
```


Expected Output:


ChatGPT: 

1. Connection
2. Cable
3. Tracking
4. Support



Copilot:

1.If a laptop is not turning on, check the power adapter.
2.If a mobile phone is not charging, check the charging cable.
3.Customers can track their orders using the tracking number.
4.A damaged product can be reported to customer support.


Purpose
To help the AI tool identify suitable missing words and generate meaningful answers based on the given context.

### Preceding Question Prompting

Definition
Preceding Question Prompting is a technique in which a related question is provided before the main question to give the AI tool context and guide it to generate a relevant response.

**Prompt**

```text
Act as a customer support chatbot.

Why do customers need to track their orders?
How does order tracking help customers know their delivery status?

A customer asks,
'I ordered a laptop five days ago, but it has not been delivered yet. What should I do?'

Provide a simple and friendly response with helpful instructions.
```


Expected Output:


Chat Gpt:

Order tracking helps customers know the current location and delivery status of their purchased products.


Hello! Thank you for contacting .

I understand that your laptop has not arrived yet. Don't worry!

Please share your order ID so that we can check the delivery status and provide you with an update.

Thank you for your patience!


Copilot:

Customers need to track their orders so they can see where their package is and when it is expected to arrive. Order tracking helps customers stay updated on the delivery status and know if there are any delays.

Customer: "I ordered a laptop five days ago, but it has not been delivered yet. What should I do?"

Support Response:

Hello! 😊 I'm sorry to hear that your laptop has not arrived yet.

Please check your order tracking number to view the latest delivery status. If the package shows a delay or there are no recent updates, contact customer support with your order number.

We will review your order, check the shipment status, and help resolve the issue as quickly as possible. Thank you for your patience!


### Purpose
To provide context before the main question so that the AI tool generates relevant, meaningful, and helpful responses.



### Comparison of Prompting Techniques

The four prompting techniques are compared based on their purpose, output format, and usage in the customer support chatbot.

| Prompting Technique | Purpose | Output Format | Application |
|---|---|---|---|
| Straightforward Prompting | Gives direct and clear instructions. | Simple text response | Provides troubleshooting steps. |
| Tabular Format Prompting | Organizes information systematically. | Rows and columns | Displays customer problems and solutions. |
| Missing Word Prompting | Fills blanks with suitable words. | Completed sentences | Identifies missing customer support information. |
| Preceding Question Prompting | Provides context before the main question. | Context-based response | Answers customer queries effectively. |


### Comparison of AI Tool Outputs

| Prompting Technique | ChatGPT Output | Copilot Output |
|---|---|---|
| Straightforward Prompting | Generated detailed troubleshooting steps in a friendly tone. | Generated clear and simple troubleshooting instructions. |
| Tabular Format Prompting | Presented possible causes, checks, and solutions in a structured table. | Generated an organized table with customer problems and solutions. |
| Missing Word Prompting | Filled the missing words correctly based on the given context. | Completed the sentences with suitable words. |
| Preceding Question Prompting | Generated a contextual and conversational customer support response. | Generated a relevant response based on the preceding questions. |


### Conclusion

Thus, ChatGPT and Microsoft Copilot were compared using four different prompting techniques. Their outputs were evaluated based on accuracy, relevance, clarity, completeness, and user-friendly communication.


### Conclusion

All four prompting techniques were successfully implemented using the customer support chatbot scenario. Each technique generated different types of responses based on the given instructions. These techniques help improve the clarity, relevance, and organization of AI-generated responses.



### Result: 
The various types of Prompts are executed successfully with generated the report.




# Result: Thus the Prompts were exected succcessfully.

