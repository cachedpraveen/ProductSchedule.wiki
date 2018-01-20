Use product schedules to determine the payment and delivery cycles for products that are paid or delivered over time.
1) A quantity schedule determines when a product is delivered.
2) A quantity schedule is suitable if your customers pay once but receive the product in increments, for example, as with an annual magazine subscription for a monthly magazine. A quantity schedule defines the dates, the number of units, and the number of instalments for payments, shipping, or other use as determined by your company.

In this post, we are going to talk about Product Schedule, Salesforce doesn't support product schedule in Lightning I have created a sample application that can be used as Product Schedule. For this application, I am using a custom object Opportunity LineItem Schedule Shadow(at![Config](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.46.51%20PM.png). 
* Need add products to opp
![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.54.47%20PM.png)
![Product Sce](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.55.19%20PM.png)
* Components
  * product schedule (Main Component) 
      * OppProductSearch (search Component)
       ![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.55.28%20PM.png)
      * OppProductSearchResult (Product search results)
       ![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.55.48%20PM.png)![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.56.01%20PM.png)
      *  ProductSchTable (Product schedule list) 
         * ProductSchRow
![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.56.25%20PM.png)
         * OppLineItemRow
![](https://github.com/cachedpraveen/Impages/blob/master/Screen%20Shot%202018-01-19%20at%209.56.46%20PM.png)
*  Evenets
   *  c:Evt_OppLineItemSel
      * Event use to pass Oppline from Product Search Results and Oppline Item Row component.
   * c:Evt_ProdSchButton  
     *  Event used to manage buttons(back, Next and Save)  in ProductSchTable component.
   * C:Evt_UpdateProdSchList
      * This Event used to get updated ProdSchedule list from server event fired from Opplineitem Component 
             on delete of record.
   * c:Evt_ValidateSaveProdSchs
      * This Event used to validate the ProdSchedule records before saving them.
   * c:Evt_RemoveProdSchRow
      * This Event used to remove the record from List when user clicks on delete button MessageComponent

Product Schedules in Lightning
Code: https://github.com/cachedpraveen/ProductSchedule



