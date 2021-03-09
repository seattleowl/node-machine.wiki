This will teach you how to make a addition machine. Check out the final project [here](https://seattleowl.com/node-machine/?d=W3sidHlwZSI6Im5vZGUiLCJub2RlIjoibnVtYmVyIiwidmFsdWUiOiI0NiIsInBvc2l0aW9uIjp7IngiOiIyNDVweCIsInkiOiIxNTJweCJ9fSx7InR5cGUiOiJub2RlIiwibm9kZSI6Im51bWJlciIsInZhbHVlIjoiMzIiLCJwb3NpdGlvbiI6eyJ4IjoiMjQ1cHgiLCJ5IjoiMjM4cHgifX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJhZGQiLCJwb3NpdGlvbiI6eyJ4IjoiNTMzcHgiLCJ5IjoiMTY1cHgifX0seyJ0eXBlIjoibm9kZSIsIm5vZGUiOiJhbGVydCIsInBvc2l0aW9uIjp7IngiOiI4MjRweCIsInkiOiIyODZweCJ9fSx7InR5cGUiOiJ3aXJlIiwiYWN0aXZlIjpmYWxzZSwicDEiOlswLDBdLCJwMiI6WzIsMF19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzEsMF0sInAyIjpbMiwxXX0seyJ0eXBlIjoid2lyZSIsImFjdGl2ZSI6ZmFsc2UsInAxIjpbMiwyXSwicDIiOlszLDFdfSx7InR5cGUiOiJub2RlIiwibm9kZSI6InN0YXJ0IiwicG9zaXRpb24iOnsieCI6IjgyOXB4IiwieSI6IjEzMHB4In19LHsidHlwZSI6IndpcmUiLCJhY3RpdmUiOmZhbHNlLCJwMSI6WzQsMF0sInAyIjpbMywwXX1d&t=Addition%20Tutorial&a=seattleowl&p=Add+two+numbers+together.).

When you start you will have a blank page: 

![Screen Shot 2021-03-08 at 10 56 52 AM](https://user-images.githubusercontent.com/32573897/110367793-ff800c00-7ffc-11eb-8f44-0918f1a1f69f.png)

Then, right click anywhere to open up the **Add Menu**. It should look like this:

![Screen Shot 2021-03-08 at 10 58 01 AM](https://user-images.githubusercontent.com/32573897/110367920-276f6f80-7ffd-11eb-9146-567ce692a2ba.png)

Hover on the "Number" option. You should see multiple options under it pop up. Click on the option **under the Number sub-menu** called "Number" to create a Number node. It should look like this:

![Screen Shot 2021-03-08 at 10 59 51 AM](https://user-images.githubusercontent.com/32573897/110368108-6a314780-7ffd-11eb-95b5-400e45f5f8ea.png)

Add another Number below it and a **Add** (also in the number sub-menu) node. It should now look something like this:

![Screen Shot 2021-03-08 at 11 01 37 AM](https://user-images.githubusercontent.com/32573897/110368271-a9f82f00-7ffd-11eb-9602-c54521df945b.png)

You can move the nodes around by dragging the blue part.

Now, click on one of the yellow circles (called a pin) sticking out of the number nodes. If you move your mouse you'll see this:

![Screen Shot 2021-03-08 at 11 03 29 AM](https://user-images.githubusercontent.com/32573897/110368471-ecba0700-7ffd-11eb-8a30-036eb58b3f49.png)

This is called a Wire. If you click on a pin on the **left side** of the add node,

![Screen Shot 2021-03-08 at 11 04 44 AM](https://user-images.githubusercontent.com/32573897/110368685-3efb2800-7ffe-11eb-90ac-f6a6746278a3.png)

you'll get this:

![Screen Shot 2021-03-08 at 11 06 42 AM](https://user-images.githubusercontent.com/32573897/110368792-5f2ae700-7ffe-11eb-9cc6-344a3a079454.png)

Connect the other number to the other yellow circle on the Add node.

![Screen Shot 2021-03-08 at 11 06 55 AM](https://user-images.githubusercontent.com/32573897/110368826-66ea8b80-7ffe-11eb-83cd-15e842182741.png)

Now, enter in two numbers to the nodes:

![Screen Shot 2021-03-08 at 11 08 17 AM](https://user-images.githubusercontent.com/32573897/110368992-97322a00-7ffe-11eb-8eaf-d9858a51c930.png)

and add a **Alert** node (Under the Output sub-menu)

![Screen Shot 2021-03-08 at 11 09 19 AM](https://user-images.githubusercontent.com/32573897/110369119-c8125f00-7ffe-11eb-8914-bac4885f3903.png)
![Screen Shot 2021-03-08 at 11 09 27 AM](https://user-images.githubusercontent.com/32573897/110369105-c21c7e00-7ffe-11eb-9842-2571a81b08c7.png)

Now, to finish it, connect the right yellow **pin** to the green pin. The different colors represent different types of data. Yellow represents numbers. Green represents **strings**, or text.

![Screen Shot 2021-03-08 at 11 11 31 AM](https://user-images.githubusercontent.com/32573897/110369289-0b6ccd80-7fff-11eb-8fa8-f201aeb41b59.png)

You might notice that the wire is gray. Gray wires appear when you connect two different types. The program will automatically convert the number into a string, and this is perfectly fine.

If you right click on the Alert node and press Run, it should show a pop-up with the sum of the two numbers.

![Screen Shot 2021-03-08 at 11 12 19 AM](https://user-images.githubusercontent.com/32573897/110369360-28090580-7fff-11eb-8e1b-d4b6b85957d4.png)

[[Next|flow-tutorial]]