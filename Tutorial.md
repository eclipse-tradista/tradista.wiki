# Interest Rate Swaps management with Tradista

Tradista can be used to manage a portfolio of several types of financial operations.
Let's take for this tutorial the example of Interest Rate Swaps 

## 1. Create a book

You will first need to setup a book in order to be able to create an operation.

Go to _**Referential &rarr; Books**_

![image](https://user-images.githubusercontent.com/26181104/175825463-40260e13-750c-48a5-b1fa-ddcd23144f78.png)

Enter a name and a description. We create for this tutorial a book named "_TutorialBook_". 

![image](https://user-images.githubusercontent.com/26181104/175868886-b864a036-0e81-45de-9044-24ad1670ea40.png)

## 2. Create a counterparty

You will also have to declare in Tradista the counterparty you are dealing with.

Go to _**Referential &rarr; Legal Entities**_

![image](https://user-images.githubusercontent.com/26181104/175933498-dac5f15c-65f5-4801-8065-8066ba0bfc9d.png)

Enter short and long names, specify "_Counterparty_" as role and enter optionally a comment to describe the counterparty.
The short name is a code that will represent the counterparty in the trade booking screens and the reports. The long name is a detailed name of the counterparty, you will generally put there the full name of the compagny. We create for this tutorial a counterparty named "_TUTOCPTY_". 

![image](https://user-images.githubusercontent.com/26181104/175934001-8badc4c0-9905-4458-8998-dfbf4baa57bd.png)

## 3. Create curves

Next step is to create curves in Tradista. Usually, curves are imported from Market Data providers or generated from prices of underlying products as bonds or swaps.
For this tutorial, we will manually create curves in Tradista.

(work in progress)