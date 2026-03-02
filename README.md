Criteria
Question 1 - Create Azure Open AI client
Successfully parse the config file to access the Azure OpenAI model. (5 marks)
Comments
Successfully parsed the configuration file to access the Azure OpenAI model. The implementation is clean, efficient, and handles the retrieval of necessary keys and endpoints correctly.

💡 Suggestions for improvement (optional, since no marks were deducted):

Consider adding basic error handling or logging in case the config file is missing or contains incorrect keys.

Using environment variables alongside config files can improve security for sensitive data.
Points
5/5
Criteria
Question 2 - Define the zero shot prompt, and extract the model response
Write down the zero shot prompt (1 marks), and the message roles (1 marks) to generate lesson hooks for a grade 8 topic, extract the model response (2 marks), and print the response of the model (1 marks).
Comments
You effectively crafted a clear and appropriate zero-shot prompt to generate lesson hooks for a grade 8 topic, demonstrating a solid understanding of prompt design (1/1 mark).

The message roles were well-defined, correctly setting up the system and user messages to guide the model interaction (1/1 mark).

You successfully extracted the model’s response from the API output in a clean and readable format (2/2 marks), ensuring the relevant content was isolated for further use.

Finally, you properly printed the response, making it easy to review and verify the model’s output (1/1 mark).

💡 Suggestions for Enhancement:

Consider adding brief comments explaining each step for better readability.

Optionally, provide a short reflection on how you designed the zero-shot prompt to maximize output quality.
Points
5/5
Criteria
Question 3 - Refine the response of the model for two different values of temperature.
Refine the response of the model in Question 2 by using two or more values of temperature. (2 marks) Write down your insights after running all the prompts. (3 marks)
Comments
You refined the model’s response effectively by experimenting with two or more temperature values, showing understanding of how temperature impacts creativity and randomness (1.5/2 marks).

Your insights after running all prompts demonstrate a good reflection on the results, highlighting differences in response style and quality (2.5/3 marks).

💡 Suggestions for Improvement:

Provide more detailed comparisons of how specific temperature values affected the output.

Discuss any trade-offs observed, such as creativity vs. coherence.

Include concrete examples from the different temperature settings to support your insights.
Points
4/5
Criteria
Question 4 - Define the system message for a few shot prompt messages. Write down your insights on the response of the model
Define the system message for a few shot prompt messages. (2 marks)  Write down your insights from the response (3 marks)
Comments
You defined the system message for the few-shot prompt clearly, showing a good understanding of setting the context for the model (1.5/2 marks).

Your insights from the model’s response were thoughtful and demonstrated a solid grasp of how the few-shot prompt influenced the output (2.5/3 marks).

💡 Suggestions for Improvement:

Make the system message more detailed or explicit to better guide the model’s behavior.

Expand your insights by including specific examples from the response.

Reflect on how the few-shot approach compares with zero-shot prompts in terms of output quality and relevance.
Points
4/5
Criteria
Question 5 - Create a chain of thought prompt and use it to extract a response from the model. Write down your insights from the response
Create a chain of thought prompt using the criteria mentioned in the notebook as a reference. (5 marks) Print out the response of the model and display atleast 2 choices that the model has provided as a response (5 marks)
Comments
You created a chain of thought prompt following the notebook’s criteria, demonstrating an understanding of guiding the model to reason through problems (4/5 marks).

You printed the model’s response and showed at least two choices, but the responses could have been presented more clearly or fully to highlight the differences (4/5 marks).

💡 Suggestions for Improvement:

Ensure the chain of thought prompt fully aligns with the reference criteria and clearly encourages step-by-step reasoning.

Present the multiple choices from the model in a clearer format to better compare and contrast them.

Discuss briefly how these choices differ and what that implies about the model’s reasoning process.
Points
8/10
Criteria
Question 6 - Refine the prompt by providing examples for the model to refer to and by varying the top p values.
Refine the prompt by including clear, concrete examples that the model can reference as guidance, which helps it better understand the desired structure and style of the output. (5 marks) Additionally, experiment with adjusting the top-p (nucleus sampling) values to introduce variation in the generated responses (5 marks)
Comments
You refined the prompt well by including concrete examples that help the model understand the desired structure and style, which improved output clarity (4/5 marks).

You experimented with adjusting the top-p values to vary the responses, demonstrating awareness of nucleus sampling, though the exploration could be deeper or better documented (4/5 marks).

💡 Suggestions for Improvement:

Provide more varied and detailed examples in the prompt to guide the model even more clearly.

Include specific observations or comparisons on how different top-p values affected the results.

Discuss any trade-offs noticed between creativity and coherence with different top-p settings.
Points
8/10
Criteria
Question 7 - Add penalties to refine the prompt response in Question 6 further and write down your insights on the responses
Apply penalties (such as frequency or presence penalties) to control repetition and encourage variety in the model’s output. (2 marks) After doing this, you should write down your insights on how these penalties influenced the responses — for example, noting whether the answers became less repetitive, more creative, or more focused. The goal is to show that you can both use penalties effectively and reflect thoughtfully on the changes they produce. (3 marks)
Comments
You effectively applied frequency and presence penalties to the model’s prompts, successfully controlling repetition and encouraging more varied outputs (2/2 marks).

Your insights clearly reflected a thoughtful analysis of how these penalties influenced the responses. You noted improvements such as reduced repetition and increased creativity or focus, demonstrating a strong understanding of penalty parameters and their impact on model behavior (3/3 marks).

💡 Suggestions for Continued Excellence:

Keep experimenting with different penalty values to fine-tune output variety and relevance.

Consider combining penalties with other parameters like temperature or top-p for even more nuanced control.

Continue providing detailed reflections supported by concrete examples from your results.
Points
5/5
Criteria
Overall notebook
Overall notebook should have:
     a. Well commented code
     b. Structure and flow
Comments
Excellent work on maintaining a clear and professional standard throughout the notebook. The code is well-commented, making it easy to follow the logic and understand the purpose of each section. Additionally, the overall structure and flow are logical and coherent — each step builds smoothly on the previous one, which enhances readability and comprehension.

💡 Suggestions for Enhancement (Optional):

Consider adding section headers or markdown summaries before major blocks of code to give quick overviews of what each part does.

If applicable, including visual output (e.g., charts or tables) or a brief conclusion at the end could further strengthen the presentation.
Points
5/5
