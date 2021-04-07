In this tutorial we will be creating a simple quiz. The finished project can be found [here](https://seattleowl.com/node-machine/?d=W3sidHlwZSI6Im5vZGUiLCJub2RlIjoiaWYiLCJwb3NpdGlvbiI6eyJ4IjoiMTQyM3B4IiwieSI6IjMxMHB4In19LHsidHlwZSI6Im5vZGUiLCJub2RlIjoicHJvbXB0IiwicG9zaXRpb24iOnsieCI6Ijc1NXB4IiwieSI6IjI5NHB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzEsM10sInAyIjpbMCwwXX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJzdHJpbmciLCJ2YWx1ZSI6IkRvIHlvdSBsaWtlIG93bHM/ICh5L24pIiwicG9zaXRpb24iOnsieCI6IjQ3MnB4IiwieSI6IjM3NHB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzIsMF0sInAyIjpbMSwxXX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJlcXVhbHMiLCJwb3NpdGlvbiI6eyJ4IjoiMTExMXB4IiwieSI6IjMwMXB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzEsMl0sInAyIjpbMywxXX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJzdHJpbmciLCJ2YWx1ZSI6InkiLCJwb3NpdGlvbiI6eyJ4IjoiNzQ2cHgiLCJ5IjoiMjIwcHgifX0seyJ0eXBlIjoid2lyZSIsImFjdGl2ZSI6ZmFsc2UsInAxIjpbNCwwXSwicDIiOlszLDBdfSx7InR5cGUiOiJ3aXJlIiwiYWN0aXZlIjpmYWxzZSwicDEiOlszLDJdLCJwMiI6WzAsMV19LHsidHlwZSI6Im5vZGUiLCJub2RlIjoiYWxlcnQiLCJwb3NpdGlvbiI6eyJ4IjoiMTc1MHB4IiwieSI6IjIzOXB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzAsMl0sInAyIjpbNSwwXX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJzdHJpbmciLCJ2YWx1ZSI6IkNvb2whIiwicG9zaXRpb24iOnsieCI6IjE0MjNweCIsInkiOiIyMjFweCJ9fSx7InR5cGUiOiJ3aXJlIiwiYWN0aXZlIjpmYWxzZSwicDEiOls2LDBdLCJwMiI6WzUsMV19LHsidHlwZSI6Im5vZGUiLCJub2RlIjoiYWxlcnQiLCJwb3NpdGlvbiI6eyJ4IjoiMTc2NHB4IiwieSI6IjUxM3B4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzAsM10sInAyIjpbNywwXX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJzdHJpbmciLCJ2YWx1ZSI6Ik9oLiIsInBvc2l0aW9uIjp7IngiOiIxNDI1cHgiLCJ5IjoiNDcycHgifX0seyJ0eXBlIjoid2lyZSIsImFjdGl2ZSI6ZmFsc2UsInAxIjpbOCwwXSwicDIiOls3LDFdfSx7InR5cGUiOiJub2RlIiwibm9kZSI6InN0YXJ0IiwicG9zaXRpb24iOnsieCI6IjQ3MnB4IiwieSI6IjIyNnB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzksMF0sInAyIjpbMSwwXX1d&t=Quiz%20Tutorial&a=seattleowl&p=Simple+quiz+about+owls.+(There%27s+no+wrong+answer)).

To start, you will have a blank page:

![Screen Shot 2021-03-08 at 10 56 52 AM](https://user-images.githubusercontent.com/32573897/110367793-ff800c00-7ffc-11eb-8f44-0918f1a1f69f.png)

This tutorial assumes you have read the [[basic tutorial]].

Bring up the **Add Menu** and create a On Start node (Under flow.)
This node is run when press the "Start" button in the description page.

![Screen Shot 2021-03-08 at 1 24 56 PM](https://user-images.githubusercontent.com/32573897/110383833-b71f1900-8011-11eb-9962-86cc9b946e89.png)

You might notice it has a blue diamond pin. **Blue represent flow.** You can only connect flow to flow, therefore it has a different shape than other types. Flow is basically us telling the program what to do next. If we add a Alert node, you can see it has a flow input and output (input on the left, output on the right.) You can connect the On Start node's flow output to the Alert node's flow input. It should look like this:

![Screen Shot 2021-03-08 at 3 51 31 PM](https://user-images.githubusercontent.com/32573897/110397148-2868c700-8026-11eb-9b86-f77663b5d4df.png)

Next, let's add a **string** node (under the string category). You can type in whatever you want, as **string is just a fancy way to say plain text.** Then, connect the two string pins together. It should look like this:

![Screen Shot 2021-03-08 at 3 56 27 PM](https://user-images.githubusercontent.com/32573897/110397514-d8d6cb00-8026-11eb-9b93-9232be70de6d.png)

Now, let's run the On Start node. **You might notice that this is the same as just running the alert node.** But, let's say that we want to say something after that. We can do that like so:

![Screen Shot 2021-03-08 at 3 58 36 PM](https://user-images.githubusercontent.com/32573897/110397667-26ebce80-8027-11eb-9550-89d5c2ec2c4e.png)

Now, when we run the On Start node, it will say them one after another. You can follow the flow wires to see the order that they will execute in. 

Remove everything except the On Start node. (right-click a node, then press remove node)

![Screen Shot 2021-03-08 at 4 01 10 PM](https://user-images.githubusercontent.com/32573897/110397861-81852a80-8027-11eb-8f72-0ec803d5f1ae.png)

Now, we can start to make a quiz/poll. To start, add a get input node (under string) and connect the On Start's flow pin to it:

![Screen Shot 2021-03-08 at 4 03 42 PM](https://user-images.githubusercontent.com/32573897/110398044-dcb71d00-8027-11eb-8a23-6ad07a7958b5.png)

This node takes a prompt (the question to ask) and returns the user's input. Connect a new String to the prompt value, then run the On Start node. You should see something like so:

![Screen Shot 2021-03-08 at 4 08 03 PM](https://user-images.githubusercontent.com/32573897/110398318-78e12400-8028-11eb-8b0f-15c3ce2fdf65.png)

Let's say we want to know if the person like owls. We can put our question into the string, in this case I'm going to put "Do you like owls? ". Next, I want to give a response based on what the person said. To do this, we need an **If** node (under the flow category.) Connect the flow output from the Get Input node to the input on the If node like so:

![Screen Shot 2021-03-08 at 4 12 47 PM](https://user-images.githubusercontent.com/32573897/110398665-218f8380-8029-11eb-9f22-ab3413cb8b33.png)

Next, add a **Equals** node (under boolean.) This will check if two values are equal to each other, and return a **boolean**, which is a true or false value. Boolean values are represented by red pins. It will look like so:

![Screen Shot 2021-03-08 at 4 16 04 PM](https://user-images.githubusercontent.com/32573897/110398858-96fb5400-8029-11eb-9ec4-39d0816369dd.png)

You might of noticed the gray pins. They are a special type of pin called **any**. As you probably guessed, this pin can take any type.
In this case we want to check if the user typed in "yes". To do this we need to connect one of the A/B inputs to the user input from the Get Input node. The other we can connect to a new String node, like so:

![Screen Shot 2021-03-08 at 4 20 44 PM](https://user-images.githubusercontent.com/32573897/110399187-3ddff000-802a-11eb-9962-aed8de3d4f9d.png)

Then, connect the two boolean pins between Equals and If. After that, we will need two new Alert nodes:

![Screen Shot 2021-03-08 at 4 22 38 PM](https://user-images.githubusercontent.com/32573897/110399321-81d2f500-802a-11eb-9d4a-63f4340a56a2.png)

You might of noticed that the If node has **two** flow outputs, "Then" and "Else". The If node's purpose is to split one flow wire into two, based on a boolean value. If the boolean is true, the Then flow wire will be triggered. Otherwise, the Else flow wire will be triggered.

Finally, connect the If node's two flow outputs to the separate Alert flow inputs. Now, all we need to do is connect the Text inputs of the Alert nodes to separate String nodes.

The final Machine looks like this:

![Screen Shot 2021-03-08 at 4 28 34 PM](https://user-images.githubusercontent.com/32573897/110399805-56043f00-802b-11eb-82bb-d9a452425bd5.png)
