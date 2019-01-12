# AddNewChart Module
Adds a new chart that is empty (no series) and type not defined. These are added later by the coder in their calling routine.

Example code to use:

***
`Dim MyChart As Chart`  
`Set MyChart = AddNewChart("MyDataChart")`  
`With MyChart`  
`  .ChartType = xlXYScatter`  
`  .ChartArea.Left = Range("A1").Left`  
`  .ChartArea.Top = Range("A1").Top`  
`  .SeriesCollection.NewSeries`  
`  With .SeriesCollection(1)`  
`    .Values = "={1,2,3,4}"`  
`    .XValues = "={5,7,8,10}"`  
`    .Name = "=""Data"""`  
`  End With`  
`End With`  
