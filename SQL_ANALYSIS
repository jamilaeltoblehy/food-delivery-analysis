SELECT round(sum(total)) as TOTAL_MARKET_SALES, count(order_id) as NB_orders
FROM food_data.orders


select app, round(sum(total)) as SALES_PER_APP, round(sum(total)/ (select sum(total) from food_data.orders) * 100) as Market_share, round(avg(total)) as average_cart
from food_data.orders
group by app
order by SALES_PER_APP desc


select city, round(sum(total)) as TOTAL_CITY_SALES, round(sum(total)/(select sum(total) from food_data.orders)*100) as MARKET_SHARE_CITY, round(avg(total),2) as Average_cart_per_city
from food_data.orders
group by city
order by TOTAL_CITY_SALES desc


SELECT cuisine, count(*) as NB_ORDERS_PER_CUISINE
from food_data.orders
group by cuisine
order by NB_ORDERS_PER_CUISINE desc
