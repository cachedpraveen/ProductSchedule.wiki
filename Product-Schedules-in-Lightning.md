Use product schedules to determine the payment and delivery cycles for products that are paid or delivered over time.
1) A quantity schedule determines when a product is delivered.
2) A quantity schedule is suitable if your customers pay once but receive the product in increments, for example, as with an annual magazine subscription for a monthly magazine. A quantity schedule defines the dates, the number of units, and the number of instalments for payments, shipping, or other use as determined by your company.

In this post, we are going to talk about Product Schedule, Salesforce doesn't support product schedule in lighting I have created a sample application that can be used as Product Schedule. For this application, I am using a custom object Opportunity LineItem Schedule Shadow(attached configuration). 
1). Components
  1.1) product schedule (Main Component) 
      1.1.1)OppProductSearch (search Component)
      1.1.2)OppProductSearchResult (Product search results)
      1.1.3) ProductSchTable (Product schedule list) 
         1.1.3.1)ProductSchRow
         1.1.3.2)OppLineItemRow
2) Evenets
   2.1) c:Evt_OppLineItemSel
      2.1.1)Event use to pass Oppline from Product Search Results and Oppline Item Row component.
   2.2) c:Evt_ProdSchButton  
      2.2.1) Event used to manage buttons(back, Next and Save)  in ProductSchTable component.
   2.3) C:Evt_UpdateProdSchList
      2.3.1) This Event used to get updated ProdSchedule list from server event fired from Opplineitem Component 
             on delete of record.
   2.4) c:Evt_ValidateSaveProdSchs
      2.4.1) This Event used to validate the ProdSchedule records before saving them.
   2.5) c:Evt_RemoveProdSchRow
      2.5.1) This Event used to remove the record from List when use clicks on delete button MessageComponent




