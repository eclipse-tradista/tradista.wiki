# Interest Rate Swaps management with Eclipse Tradista

Eclipse Tradista can be used to manage a portfolio of several types of financial operations.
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

## 4. Create a Pricing Parameters Set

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

## 5. Book a deal !

We are now ready to book our first deal ! Don't worry, the previous steps are generally performed only once and will rarely change.

For each product type, a dedicated window can be used to book trades with counterparties defined in the system.

The windows are made of four blocks: a form to enter the trade data, a table showing the market data that can be useful for the trade booking, another form for pricing and a summary of the book content:

![imagen](https://user-images.githubusercontent.com/26181104/179392773-979a6d7b-e545-4eb6-b152-868b354eff83.png)

Let’s book an IR  Swap. Go to the _**Trades &rarr; IRSwap**_ window.

![imagen](https://user-images.githubusercontent.com/26181104/180264649-4755cf2b-bcb2-414b-b591-eabf797fe78c.png)

Let’s buy an IR Swap where we will receive EURIBOR 3M + 1 bp every 6 months during 3 years and where we will pay 1% at the same frequency. The notional is 1 million. The counterparty is _TUTOCPTY_ and the book is _TutorialBook_. The currency is euro. The trade and settlement dates are today. Day Count Convention is 30/360.

![imagen](https://user-images.githubusercontent.com/26181104/180266650-e3d180e9-0f8b-4d2c-bb93-5e0c44d06d34.png)

## 6. Price a deal !

Before saving the trade, it is possible to estimate some pricing measure. Let’s estimate the Fixed Leg Present Value as of today, using the _TutorialPPS_ Pricing Parameters Set. The curves precedently created are used by the pricer to discount the cash flows of the fixed leg and to estimate the value of the EURIBOR 3M  index in the future. In our example, we estimate a Present Value for the Fixed leg equals to 19021 euros. 
Other measures are available, try them out.

![imagen](https://user-images.githubusercontent.com/26181104/180268182-35fa138f-76df-4f24-9323-96d59e8ce488.png)

## 7. Position Management

In Tradista, you build "Position Definitions", definition made of aggregation criteria and scope. Available Aggregation criteria are book, product type, product and counterparty.
It is possible to calculate positions in Real Time or on demand.

Create a '_Tuto Pos_' position using the _**Positions &rarr; Position Definitions**_ window. 

![imagen](https://user-images.githubusercontent.com/26181104/180269903-8ebb1d5c-c8a8-4aee-85e6-dda06e775d63.png)


This position should be set with the _TutorialBook_ book, the EUR currency, the '_TutorialPPS_' Pricing Parameters Set, the IRSwap product type. Real Time should be unticked.

![imagen](https://user-images.githubusercontent.com/26181104/180270934-10401504-c986-4714-91db-e8c1d659a9f1.png)

Use a Position Calculation job to calculate the position as of today. Go to _**Batch &rarr; Jobs Management**_

![imagen](https://user-images.githubusercontent.com/26181104/180271909-b21d8195-f300-4978-b4e9-4e25ee28e15f.png)

Click on "_Create a new job_"

![imagen](https://user-images.githubusercontent.com/26181104/180272295-49fe39af-4c91-4ab0-b1ba-9215cbea7cda.png)

Name the job "_TutoPos_" and select "_PositionCalculator_" as job type, then click "_Create_".

![imagen](https://user-images.githubusercontent.com/26181104/180272825-b0f0e987-b2cf-4be3-b9f0-2f6bf1100484.png)

Load the job, set the properties _PositionDefinition_ to _TutoPos_ and _ValueDateTime_ to the current date and time using this format: dd/mm/yyyy hh:mm:ss. 

![image](https://user-images.githubusercontent.com/26181104/180620745-aa080438-ae75-4ff0-939c-f1d2b2c8fb19.png)

Yo can now save the job then click Run to execute it.

Open a position report (_**Report &rarr; Position**_ in the menu)

![image](https://user-images.githubusercontent.com/26181104/180622436-99a24b59-f123-430e-84e1-b9fe78a216e4.png)

Select _TutoPos_ as PositionDefinition and load the result, the calculated position is displayed.

![image](https://user-images.githubusercontent.com/26181104/180622685-189325a2-b8bd-4a7b-9220-fbc69c2f153d.png)

Here we can see the unrealized profit calculated from the IRS trade previously booked.
Tradista allows to calculate any kind of position this way.

It is now the end of this tutorial, I hope you appreciated it, you can contact me anytime for questions or comments.

 
