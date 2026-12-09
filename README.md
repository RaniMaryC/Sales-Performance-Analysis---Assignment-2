Project Title: Sales Performance Analysis DashboardDescription:
Power BI dashboard for Sales & Profit Analysis with DAX calculations, measures, and interactive visuals.DAX Calculations:Category Type = [Category] & " - " & [Sub-Category]Revenue per Order = [Amount] * [Quantity]Sales Category = IF([Amount] > AVERAGE('Order Details'[Amount]), "Above Average", "Below Average")Measures:Order Count = DISTINCTCOUNT('Order Details'[Order ID])Average Profit in Delhi = CALCULATE(AVERAGE('Order Details'[Profit]), 'List of Orders'[City] = "Delhi")Year-to-Date (YTD) Sales = TOTALYTD(SUM('Order Details'[Revenue per Order]), 'List of Orders'[Order Date])Visualizations:Sales Target Achievement by Category - Clustered Column ChartMax Profit Margin by Sub-Category - Donut ChartMonthly Sales Trend - Line ChartProfit vs Quantity by Sub-Category - Scatter ChartTotal Sales Amount and Target - CardsSales Performance Matrix - MatrixGeographic Sales Analysis - MapSales Distribution by Sub-Category - TreemapOrder Count Analysis by State - Funnel ChartDashboard Layout:
Title: Sales & Profit Analysis
Top Row: KPI Cards - Total Sales, Sum of Target, Minimum Target
Middle Row: Scatter, Treemap, Funnel
Bottom Row: Area Chart, Donut, Bar Chart
Slicers: State, Sub-Category, Year (Button Slicer)How to Use:Open Power BI fileUse slicers to filter by State, Sub-Category, YearView KPIs and charts for insights
<img width="1151" height="742" alt="image" src="https://github.com/user-attachments/assets/1dc7ddf9-2b56-446a-a8b4-c21e60de4ade" />
