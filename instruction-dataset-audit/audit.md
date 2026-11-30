# Dolly 15K instruction dataset audit

Sha’Rise Griggs  |  ITAI-3375: Curating Data for A.I.

1. Dataset I Chose

For this lab, I chose the Databricks Dolly 15K dataset from Hugging Face. It has 15,011 examples of instructions and answers written by people. These examples can help train an AI model to follow questions and directions. I picked this dataset because it has different types of questions and I could look at the examples online. [1]

2. License Check

The dataset uses the CC BY-SA 3.0 license. This license allows people and companies to use it, including for commercial purposes. It also allows changes to the data. However, they have to give credit to the creators. If they share an adapted version of the dataset, they must follow the same license rules. I think a company could use this dataset, but it should make sure it understands those rules before using or sharing anything it creates. [1, 2]

3. Quality of the Answers

I looked at eight examples shown in the dataset preview. Five seemed clear and helpful. Three had things that I would want to double-check or improve. Here is what I found. [1]

| Example | My notes |
| --- | --- |
| Virgin Australia start date | Clear answer that matches the information given. |
| Tope or Rope fish | Short and correct classification: Tope. |
| Camel surviving without water | The answer makes it sound like hump fat directly keeps the camel hydrated. That is misleading. |
| Alice and her sisters | Correctly answers that the third daughter is Alice. |
| Tomoaki Komorida birth date | Gives the date asked for in the question. |
| Chess stalemate | Correctly says stalemate is a draw. |
| UN headquarters land | The name Rockefeller is misspelled, and the answer needs a fact check. |
| Why mobile phones are bad | The response is vague and does not explain much. |

This is only a small group of examples, so I cannot say that the whole dataset has the same number of problems. I would need to check more rows before making that kind of claim.

4. Dataset Coverage

The dataset has questions about different subjects, including sports, history, science, and everyday life. Some ask for an explanation, while others ask for a short answer or a list. I like that there is more than one type of question. [1]

One weakness is that the dataset is in English. This would not be enough by itself to train an AI to understand many languages. Databricks also says the examples were written by its employees. Because of that, I cannot assume it represents people from every background or every way of speaking. [1]

5. My Final Recommendation

I would tell the company to consider using Dolly 15K, but not until it checks more of the answers and fixes the problems it finds. The license allows commercial use with conditions, and the dataset covers several types of questions. Those are good things. But some of the answers I looked at were unclear or needed to be checked. Also, the dataset is only in English.

My decision is to use it only after more testing and cleaning. I think it could be helpful, but a company should not depend on it without checking the quality first.

Sources

[1] Databricks. “Databricks Dolly 15K” dataset card and preview. https://huggingface.co/datasets/databricks/databricks-dolly-15k

[2] Creative Commons. “Attribution-ShareAlike 3.0 Unported.” https://creativecommons.org/licenses/by-sa/3.0/
