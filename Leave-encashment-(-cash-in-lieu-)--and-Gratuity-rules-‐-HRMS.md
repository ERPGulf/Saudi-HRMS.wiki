Hello

We are sharing the rules of Leave encashment and Gratuity that we are putting on the customized HRMS software for the Gulf countries. The app will be working on top of Frappe HRMS and will be open-source licensed by MIT. Feel free to comment on our GitHub page Issues or feature requests. 

**1- What is Leave Encashment, in the context of Gulf countries and their labor laws.**

The labor laws in all Gulf countries insist on providing yearly vacation of employees in the companies with full salary during that vacation. Mostly it is one month's leave per year, but varies up and down a bit. If an employee not taking that leave, companies provide a salary for that period. Effectively it is a month's salary, let's discuss the formula in detail.

**2- What are the rules for that?**

It varies from country to country, and often companies to company.  I will try to list here for each countries

**Saudi Arabia - **
21 days leave salary for employees with 1 to 5 years of service 
30 days leave salary for employees with more than 5 years of service 

**Qatar - **
21 days leave salary for employees with 1 to 5 years of service 
28 days leave salary for employees with more than 5 years of service 

**UAE**
30 calanders days leave salary for employees more than one year of service 
2 days for each month  leave salary for employees more than six month of service ( but less than one year )

**Kuwait**
30 calanders days leave salary for employees more than one year of service 

**Oman**
30 calanders days leave salary for employees more than six months  of service  

**Bahrain**
2.5 days per month ( effectively 30 days per year ) - If an employee's period of service is less than 1 year, leave is calculated on a pro-rated basis.

**3- What difference between calendar days and working days?**

Calendar days will be calculated continuously. For example, if an employee takes leave from Apr 1-30 and if 5 days of Eid-al-fitr holdays fall in the same month, he still took 30 days of leave.

Working days will be calculated avoiding leaves in between. For example, if an employee takes leave from Apr 1-30 and if 5 days of Eid-al-fitr holidays fall in the same month, he took 25 days of leaves only

**4- How is the calculation of leave encashment **

TED=  (YLE/365) ×(365−TLT)

YLE- Yearly leave entitlement per year ( 21, 28 or 30 )
TLT - Total leave taken
TED - Entiled days after considering the leaves he is taken during the year.

Example:
Assume LE is 21 and LT is 10 . 
(21/365) * (365-10)  = 20.42 

He is entitled to 20.42 of salary

This method is basically finding Total entitled days for encashment by reducing total leaves taken from 365. 

Let me explain, if John joined on Apr-1-2022 , and he completes one year on March-31-2023. Assume he never took any leave. In that case he received 21 days salary after March-31-2023.

If he took leave of 10 days ( assume from Nov-1 to Nov-10 ) , his entitlement still starts on March-31-2023. But on that day he workied only for 355 days ( he took 10 days leave ) . So he is entitled for 20.42 days of encashment only.

Another case, he took 21 days leave during the year. Formula will be like
TED  = YLE/365*(365-TLT)
TED = (21/365) * ( 365-21 ) = 19.85 

( to make it in context, he lost salary of 21 days as his leave was without salary, and got 19.85 days of salary. Approximately, what he lost on salary , got it back from encashment. You can say, 21 days leave with salary )

 











 

