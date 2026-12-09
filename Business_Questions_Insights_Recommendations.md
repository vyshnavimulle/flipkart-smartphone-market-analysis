# Flipkart Smartphone Market Analysis: Business Questions, Insights and Recommendations

## 5. Business Questions and Answers

**Q1. Which price segment has the most smartphones?**
The mid-range segment (₹15,000 to ₹25,000) has the most phones at 39.0%. Upper-mid (₹25,000 to ₹40,000) has 27.8%, Budget (below ₹15,000) has 17.6% and Premium (above ₹40,000) has 15.6%. So about two out of three phones are priced between ₹15,000 and ₹40,000.

**Q2. Which brands have the most phones listed?**
Samsung has the most listings (42, counting storage and colour variants separately), followed by Redmi (23), OnePlus (21) and Realme (19). Samsung has almost double the listings of the next brand.

**Q3. Which brands are the most premium (highest average price)?**
Among brands with at least 5 phones, Nothing (₹43,199), iQOO (₹39,814) and Vivo (₹36,037) have the highest average prices. Nothing has only 5 phones, so its average can change quickly. Apple is not in this dataset (see section 8), so "premium" here means premium among the brands in the data.

**Q4. Which brands are the most affordable?**
Lava (₹11,214), Ai+ (₹15,232) and Redmi (₹20,201) have the lowest average prices.

**Q5. Which brands give the highest and lowest discounts?**
Motorola (37.7%), Vivo (35.8%) and Poco (35.7%) give the highest average discounts. OnePlus gives the lowest (16.0%).

**Q6. Does more RAM mean a higher price?**
Yes, mostly. The correlation between RAM and price is 0.82, the strongest in the data. The brand-and-RAM heatmap shows the price rising with RAM in almost every brand. Vivo is an exception (its 12 GB average is lower than its 8 GB average), most likely because there are very few phones in that group.

**Q7. How does storage affect the price?**
Price rises sharply with storage. The average price is ₹23,685 for 128 GB and ₹46,895 for 256 GB, so moving from 128 GB to 256 GB almost doubles the price.

**Q8. Do expensive phones get better ratings?**
Yes. The average rating rises with each segment: Budget 4.08, Mid-range 4.15, Upper-mid 4.33 and Premium 4.50. The correlation between price and rating is 0.74.

**Q9. Which phones give the best value for money (most RAM per rupee)?**
Ai+ Pulse 2 (6 GB at ₹11,999), Mivi One 5G (8 GB at ₹16,999), Xome Xm 18Pro Maxx (4 GB at ₹8,999) and Ai+ Nova 2 Power 5G (8 GB at ₹18,999) give the most RAM for the money. Most are lesser-known brands. This measure counts only RAM, not camera or processor quality.

**Q10. Is a bigger battery linked to a higher price?**
Not really. The correlation between battery and price is only 0.14. The average price is ₹29,711 for 5,000 mAh or less, ₹22,731 for 5,001 to 6,000 mAh and ₹29,903 for above 6,000 mAh, so there is no clear pattern. Big batteries appear at all price levels.

## 6. Business Insights

**1. Most phones are priced between ₹15,000 and ₹40,000.** About 67% of listings fall in this range. The price chart is skewed to the right, with the highest peak near ₹18,000, and only a few phones cost more than ₹60,000.
   
**2. Samsung has the most listings.** It has 42 listings (variants counted separately), almost double the next brand, and its phones run from budget to premium.

   
**3. Price depends mainly on RAM and storage.** Their correlations with price (0.82 and 0.77) are clearly stronger than camera (0.40) or battery (0.14). RAM and storage also move together (0.75), so their effects overlap.

   
**4. Moving up in storage costs a lot.** Going from 128 GB to 256 GB almost doubles the average price (₹23,685 to ₹46,895).

   
**5. Discount has almost no link with price.** Its correlation with price is -0.11, so cheap and costly phones are discounted in a similar way. 94.1% of phones show a discount, averaging 28.0%.

    
**6. Brands follow different discount strategies.** Motorola, Vivo and Poco give 35% to 38% off on average, while OnePlus gives only 16%.

    
**7. Premium phones are rated higher.** The average rating goes from 4.08 in Budget to 4.50 in Premium, and the Samsung Galaxy S25 series and Nothing Phone are among the top rated at 4.6. Price and rating are linked, but this does not prove that price causes the rating.

    
**8. Battery size is almost unrelated to price.** Average prices are ₹29,711 (5,000 mAh or less), ₹22,731 (5,001 to 6,000 mAh) and ₹29,903 (above 6,000 mAh). Half of all phones (102 of 205) already have a battery above 6,000 mAh.

*Note: the data is a snapshot of Flipkart's search listings (205 phone listings after cleaning), so it shows the online listing market and not actual sales. Apple iPhones are not included (see section 8).*

## 7. Business Recommendations

**1. Focus on phones between ₹15,000 and ₹40,000.** About 67% of listings are in this range, so it has the most choice and the most competition. Brands here need a clear reason for buyers to pick them.

**2. Offer 6 to 8 GB RAM under ₹20,000.** Ai+ Pulse 2 (6 GB at ₹11,999) and Mivi One 5G (8 GB at ₹16,999) already give the most RAM per rupee, so a new brand needs to match this to compete under ₹20,000.

**3. Use a big battery as a selling point in the mid-range.** Battery size is almost unrelated to price (correlation 0.14) and half of the phones already have more than 6,000 mAh, so a mid-range phone can use a big battery to stand out, but should not charge extra for it.

**4. Plan discounts by brand, not only by price.** With 94% of phones already discounted at around 28%, a small discount will not stand out. Motorola, Vivo and Poco give 35% to 38% on average while OnePlus gives only 16%, so a brand in the crowded ₹15,000 to ₹25,000 range should compare itself with these levels first.

**5. For premium phones, focus on quality and ratings.** Premium phones have the highest average rating (4.50) and usually come with 12 GB RAM or 256 GB storage, so premium sellers should highlight reviews and top-rated models like the Samsung S25 series.

**Future improvement:** adding sales volume data, more websites (Amazon) and repeated scraping over time would show real demand and price changes.

## 8. Data Limitations and Conclusion
**Limitations**
- The data is a snapshot of the first 20 pages of Flipkart's mobile search on the day of scraping, in Flipkart's own order. It shows the online listing market, not actual sales.
- 116 rows with no RAM or display text were removed. 100 were numbered promotional cards, but 16 real phone rows were also lost (including Apple iPhones, which show no RAM), so **Apple is missing** and the premium segment is based only on the brands in the data.
- Phones with the same model but different prices (colour or seller variants) are counted separately, so 205 means 205 listings, not 205 different models.
- The discount is the percentage shown by Flipkart against the listed original price.
- Ratings are missing for some new phones and were left blank.

**Conclusion**
- Most phones are priced between ₹15,000 and ₹40,000, and Samsung has the most listings.
- Price depends mainly on RAM and storage, while battery size and discount have almost no link with price.
- Premium phones have the highest ratings (average 4.50), and brands follow very different discount strategies (OnePlus 16% against Motorola 37.7%).
- Future work: add Apple and other websites, track prices over time, and add sales data to measure real demand.
