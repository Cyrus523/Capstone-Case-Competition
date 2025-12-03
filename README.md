# Capstone-Case-Competition
Code used to support the Utah MSBA Capstone Case Competition

## Repo Overview: 
This repository contains my contribution to a group project tasked with reducing/understanding cart abandonment on Coca-Cola Swire’s MyCoke360 order platform. The committed IPYB files include an extensive exploratory data analysis, a cart abandonment flag process, and a sequence mining analysis. 

## Summary of Business Problem and Project Objective
Swire Coca-Cola (Swire) recently launched MyCoke360, a B2B platform for Foodservice On-Premise (FSOP) customers to purchase Coca-Cola products. Swire is incurring losses each order cycle due to cart abandonment, where customers add products to their carts but do not submit orders by the scheduled date. This problem disrupts plant logistics, reduces revenue, and strains customer relationships.

## Our Group's Solution to the Business Problem.
Timely cart reminders within 1 day of key abandonment signals should be Swire’s main intervention, as 75% of purchases that will occur happen within that window and reminders sent only when items remain in the cart keep the outreach highly targeted. Implementing this approach could reduce cart abandonment by up to 70%, since most recoveries happen within two hours and customers who intended to purchase are likely to return when prompted. Recovery effectiveness should then be benchmarked by device type, as some users—such as Mozilla mobile—recover at significantly higher rates than others, helping Swire understand where reminders have the greatest impact. Additional improvements such as optimizing mobile/tablet experience and targeting high-abandonment brands can further enhance the overall recovery strategy and reduce revenue loss.

## Contribution to the Project
I supported the construction of the labeled cart abandonment dataset, engineered data for modeling, and conducted text-based modeling using n-grams and similar methods. His individual notebook focused on identifying behavioral patterns predicting cart abandonment and the factors influencing customer return after abandonment.

## The Business Value of the Solution.
A 70% reduction in cart abandonment can potentially lead to a ~$1 million annual profit for Swire.  

## Difficulties our Group Encountered
Overall, Our group had difficulties in creating the cart abandonment flag. There are numerous ways that a cart can be identified as abandoned. Therefore, we spent a lot of time conceptualizing how to identify an abandoned cart, so we can contextualize the data appropriately. 

## Lessons Learned.
The major lessons learned from this project is that the EDA truly sets the foundation for the modeling. It was during the EDA phase that we realized there were so many ways we could identify/flag abandoned carts. If we did not spend so much time working through the EDA/abandonment flag, our modeling would have been inaccurate and disparate.

