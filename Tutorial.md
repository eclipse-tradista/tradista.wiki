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
The short name is a code that will represent the counterparty in the trade booking screens and the reports. The long name is a detailed name of the counterparty, you will generally put there the full name of the company. We create for this tutorial a counterparty named "_TUTOCPTY_". 

![image](https://user-images.githubusercontent.com/26181104/177925552-0154f068-ce7b-41c6-97f1-a490fc14f41d.png)

## 3. Create curves

Next step is to create curves in Tradista. Usually, curves are imported from Market Data providers or generated from prices of underlying products as bonds or swaps.
For this tutorial, we will manually create curves in Tradista.

We will need for this example two curves. One will be used to discount cashflows in the EURO zone, we will use it to calculate the expected cash flows of our IRS trades, this curve will be named '_Tutorial EUR IR Curve_'. The second curve will be used to estimate the value of the EURIBOR 3M Index in the future, we will name this curve '_Tutorial EURIBOR 3M Curve_'.

With these two curves, we will be able to run Tradista pricers, used to estimate the value of our IRS trades.

Go to _**Market Data &rarr; Curves**_

![imagen](https://user-images.githubusercontent.com/26181104/179389814-06a66a16-d956-4c93-827f-1551136c0f1a.png)

Then _**Add a new curve**_

![imagen](https://user-images.githubusercontent.com/26181104/179390290-94c05008-3fb9-4e0b-98cb-793506d204b6.png)

Enter _Tutorial EUR IR Curve_ as name and keep _InterestRateCurve_ as type. Then, click _**Create**_.

![imagen](https://user-images.githubusercontent.com/26181104/179390451-4ad8a7d3-dc02-4e7f-879d-be914c87f937.png)

We will enter now some points for this curve. Load the points table as illustrated in the below screenshot then enter the value **1** for today, the value **2** in one year, **5** in two years and **8** in three years.

![imagen](https://user-images.githubusercontent.com/26181104/179390755-c4d12191-23b1-4c25-a1c1-e11ad6b19dd8.png)

Proceed similarly for the _Tutorial EURIBOR 3M Curve_ curve. Create it then enter the value **1** for today, the value **1,5** in one year, **2** in two years and **5** in three years.

We have now our curves, set with some dummy points. Next step is to have these curves configured in a Pricing Parameters Set. A Pricing Parameters Set is used to store all configuration items related to pricing, as curves. In many screens of Tradista, we can select which Pricing Parameters Set we want to use to price deals or positions.

Let's create a Pricing Parameters Set. A prerequisite for that is to create a Quote Set. A Quote Set is used to store quotes.

Go to _**Market Data &rarr; Quotes**_

![imagen](https://user-images.githubusercontent.com/26181104/179391762-79bb881e-8598-424e-b1d0-0c80853aa561.png)

Then click on _**Create a new quote set**_

![imagen](https://user-images.githubusercontent.com/26181104/179391814-909a21f5-438a-42cf-adac-23ead3698c91.png)

Enter "tutorialQuoteSet" as name then click _**Create**_.

![imagen](https://user-images.githubusercontent.com/26181104/179391894-63492244-1bdd-4093-ae29-dd46c618701e.png)


Go to _**Pricing &rarr; Pricing parameters**_

![imagen](https://user-images.githubusercontent.com/26181104/179391277-0f663a2d-83e9-4db7-80db-3abcdb3543b1.png)

Then click on _**Create a new Pricing Parameters Set**_

![imagen](https://user-images.githubusercontent.com/26181104/179391487-1a78f6aa-35f8-4d30-8615-b2b3496c9ac2.png)

Enter "TutorialPPS" an name, select the previously created "TutorialQuoteSet" then click _**Create**_.

![imagen](https://user-images.githubusercontent.com/26181104/179392014-20eb9b0f-8530-435c-af10-ee30b7a1af98.png)

Load the "TutorialPPS" Pricing Parameters Set then add the "Tutorial EUR IR Curve" curve as Discount Curve for the EUR currency:

![imagen](https://user-images.githubusercontent.com/26181104/179392102-e1d36d97-8f18-4652-8903-ba8cd03698f6.png)

Then add the "Tutorial EURIBOR 3M Curve" curve as Index Curve for the EURIBOR index:

![imagen](https://user-images.githubusercontent.com/26181104/179392180-4ae66bb9-7253-487c-b536-1c39ea30b656.png)

Then save the Pricing Parameters Set.

We are now ready to book our first deal ! Don't worry, the previous steps are generally performed only once and will rarely change.

For each product type, a dedicated window can be used to book trades with counterparties defined in the system.

The windows are made of four blocks: a form to enter the trade data, a table showing the market data that can be useful for the trade booking, another form for pricing and a summary of the book content:

![imagen](https://user-images.githubusercontent.com/26181104/179392773-979a6d7b-e545-4eb6-b152-868b354eff83.png)

 
