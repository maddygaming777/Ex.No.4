Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.• Few-shot Prompting - Chain of Thought - Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
DATE:11/12/2026
REGISTER NUMBER: 212225083003
Aim:
To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics):

Zero-shot Prompting
Few-shot Prompting
Chain of Thought
Persona Pattern
Reverse Prompting
Graph Prompting
Active Prompting
Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.
Procedure:
1. Define the Scenario and Use Case:
Scenario: An online food delivery platform wants to improve customer satisfaction, simplify food ordering, reduce delivery delays, and automate customer support using Generative AI. The system will help customers discover restaurants, recommend meals, track orders, and resolve complaints.
Target Audience: Online food customers, restaurant owners, delivery partners, and customer support teams.
Main Objectives:
Provide personalized food and restaurant recommendations.
Reduce customer waiting time through efficient order tracking.
Automate order cancellation, refund requests, and customer queries.
Improve customer satisfaction through personalized assistance.
2. Prompt Generation for Different Prompt Patterns:
A. Zero-shot Prompting
Prompt:

"Suggest 3 healthy vegetarian dinner options under ₹200 for a college student and mention one nutritional benefit of each."

Sample Output (AI Tool 1 - ChatGPT / AI Tool 2 - Gemini):

Vegetable Pulao

Key Benefit: Contains vegetables that provide essential vitamins and dietary fibre.
Paneer Chapati Roll

Key Benefit: Provides protein and carbohydrates for energy.
Idli with Sambar

Key Benefit: Provides a combination of carbohydrates, plant protein, and fibre.
B. Few-shot Prompting
Prompt:

"Classify food delivery customer feedback based on sentiment and issue category using the following examples:

Review: 'The food was delicious and delivered on time.' Sentiment: Positive | Category: Food Quality & Delivery

Review: 'My order arrived cold and late.' Sentiment: Negative | Category: Delivery Issue

Review: 'The food was good, but the packaging was damaged.' Sentiment: Neutral | Category: Packaging

Review: 'The restaurant forgot to include my drink.' Classify this review."

Sample Output:

Negative | Category: Missing Items & Order Accuracy

C. Chain of Thought (CoT) Prompting
Prompt:

"A customer orders food worth ₹600 from an online delivery platform. They receive a 15% discount coupon and pay an additional delivery charge of ₹40. Calculate the final amount payable step by step."

Sample Output:

Step 1: Original food order amount = ₹600.
Step 2: Calculate 15% discount = 15% of ₹600 = ₹90.
Step 3: Discounted food amount = ₹600 - ₹90 = ₹510.
Step 4: Add delivery charge = ₹510 + ₹40 = ₹550.
Final Amount Payable: ₹550.
D. Persona Pattern
Prompt:

"Act as a Senior Food Delivery Operations Manager with experience in customer satisfaction and logistics. An online food delivery platform receives frequent complaints about delayed orders. Suggest 3 practical solutions to improve delivery efficiency and customer experience."

Sample Output:

Improve Delivery Route Planning: Use location-based tracking and intelligent route optimization to help delivery partners select efficient routes.

Provide Real-Time Order Updates: Send automatic notifications about order confirmation, food preparation, pickup, and estimated delivery time.

Introduce Smart Customer Support: Implement an AI chatbot to handle delivery queries, cancellation requests, and complaints without unnecessary waiting.

E. Reverse Prompting
Prompt:

"I want to create an attractive promotional campaign for a new online food delivery application. Ask me 5 important questions before preparing the campaign."

Sample Output:

What is the name of your food delivery application?

Who is your target audience? (e.g., college students, working professionals, or families)

What type of food and restaurants will your application mainly offer?

What special offers will attract customers? (e.g., discounts, free delivery, or cashback)

Which promotional platform do you prefer? (e.g., Instagram, YouTube, websites, or mobile advertisements)

F. Graph Prompting
Prompt:

"Represent the relationships between the following food delivery entities as a structured knowledge graph (Node -> Relationship -> Node) to develop a recommendation system. Entities: Customer (Arun), Restaurant (Spice Garden), Food Item (Paneer Biryani), Category (Indian Cuisine), Delivery Partner (Kumar), Review (5-Star)."

Sample Output:

(Customer: madhan) --[PLACED_ORDER]--> (Food Item: Paneer Biryani)
(Food Item: Paneer Biryani) --[AVAILABLE_AT]--> (Restaurant: Spice Garden)
(Food Item: Paneer Biryani) --[BELONGS_TO]--> (Category: Indian Cuisine)
(Restaurant: Spice Garden) --[ASSIGNED_TO]--> (Delivery Partner: Kumar)
(Customer: Arun) --[GAVE]--> (Review: 5-Star) --[FOR]--> (Restaurant: Spice Garden)
G. Active Prompting
Prompt:

"Consider these 3 unclear customer queries received by an online food delivery application:

'My order is wrong.'
'It is taking too long.'
'I need a refund.'
Identify the query with the highest uncertainty, explain why it is difficult to understand, and provide an appropriate clarifying response."

Sample Output:

Query 1 ('My order is wrong.') has the highest uncertainty for an automated customer support system.
Why It Has the Highest Uncertainty:

Unclear Order Problem: The customer may have received the wrong food item, incorrect quantity, or missing items.

Multiple Possible Issues: The problem could involve incorrect ingredients, a different restaurant order, or a missing item.

Clarification Required: The chatbot must identify the exact issue before providing a suitable solution.

Ideal Clarifying Response:

"Sorry for the inconvenience! Could you please tell us whether you received a different food item, missing items, or an incorrect quantity?"

Conclusion:
In this experiment, seven different prompt engineering techniques—Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph, and Active Prompting—were successfully designed and applied to a Smart Online Food Delivery System. Through this implementation, it was observed that Zero-shot prompting provides direct responses, while Few-shot prompting improves classification accuracy through examples. Chain of Thought helps solve numerical problems, and Persona prompting generates professional recommendations. Reverse prompting collects necessary information from users, Graph prompting identifies relationships between customers, restaurants, and food items, and Active Prompting helps resolve unclear customer queries. Overall, these techniques demonstrate how Generative AI can improve food recommendations, order management, delivery operations, and customer satisfaction.

Result:
The various types of prompts were successfully designed and executed using different AI tools, and their generated outputs were evaluated through the given examples.
