# Will the Customer Accept the Coupon? - Analysis Report

## Project Overview
This project analyzes customer coupon acceptance behavior using data from the UCI Machine Learning Repository. The goal is to identify customer characteristics that predict coupon acceptance, with specific focus on bar and coffee house coupons.

## Dataset
- **Source**: UCI Machine Learning Repository (Amazon Mechanical Turk survey)
- **Size**: 12,684 observations, 26 variables (after cleaning)
- **Target**: Binary coupon acceptance (Y=1 accepted, Y=0 rejected)
- **Coupon Types**: Bar, Coffee House, Restaurant (<$20), Restaurant ($20-$50), Carry out & Take away

## Key Findings Summary

### Overall Coupon Acceptance
- **56.8%** of customers accepted coupons overall
- **Coffee House** coupons were most common (3,989 coupons)
- **Bar** coupons had lowest volume but interesting targeting patterns

### Bar Coupon Analysis (41% acceptance rate)
**🎯 High-Value Target Segments:**
- **Frequent bar-goers (>1/month) + Age >25**: 70.0% acceptance
- **Frequent bar-goers + No kids + Non-agricultural work**: 71.3% acceptance
- **Multi-criteria targeting**: 63.7% acceptance

**🔍 Key Insights:**
- **Existing bar habits** are the strongest predictor
- **Social freedom** (no children, not widowed) increases acceptance
- **Age and occupation** create meaningful segments

### Coffee House Coupon Analysis (49.9% acceptance rate)
**🎯 High-Value Target Segments:**
- **Frequent coffee visitors + Age ≤30**: 67.9% acceptance
- **Students**: 62.5% acceptance
- **10AM timing**: 64.0% acceptance (peak time)

**🔍 Key Insights:**
- **Coffee habits matter more than demographics**
- **Social situations** (with friends/partners) increase acceptance
- **Morning commuters resist** coffee coupons (-6.9% vs others)
- **Time flexibility** beats rush hour convenience

## Actionable Recommendations

### For Bar Coupon Campaigns:
1. **Target existing bar customers** with regular visit patterns
2. **Focus on adults 25+** without children as passengers
3. **Avoid agricultural/rural demographics**
4. **Use multi-criteria approach** for broader reach while maintaining effectiveness

### For Coffee House Coupon Campaigns:
1. **Target students and young frequent coffee drinkers** (highest ROI)
2. **Optimize for 10AM delivery** when acceptance peaks
3. **Focus on social situations** (friends, partners) over solo drivers
4. **Avoid rush hour commuters** - they prioritize convenience over savings

## Strategic Insights
- **Habit-based targeting** works better than demographic-only approaches
- **Lifestyle freedom** (time flexibility, no dependents) strongly predicts acceptance
- **Different coupon types** require different targeting strategies
- **Timing and context** matter significantly for acceptance

## Files in Repository
- `coupon_data_investigation.py` - Complete analysis with bar coupon focus
- `coffee_house_investigation.py` - Independent coffee house analysis
- `Will_Customer_Accept_Coupon.ipynb` - Main Jupyter notebook with visualizations
- `data/coupons.csv` - Original dataset
- `data/coupons_cleaned.csv` - Cleaned dataset

## Next Steps
1. **A/B test** identified high-value segments
2. **Expand analysis** to restaurant and carry-out coupons
3. **Develop predictive models** using identified features
4. **Analyze seasonal and geographic** factors

---
**Author**: Eva Zhang
**Date**: October 2024
**Course**: Practical Application Assignment 1
