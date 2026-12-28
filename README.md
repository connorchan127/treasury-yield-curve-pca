# Treasury Yield Curve PCA: Level, Slope, Curvature

I looked at 1, 2, 5, 10, and 30 year bond maturities to understand how they move in relation with each other, and found that 3 patterns account for 98% of the movement of these daily yields. 

## Findings

Level was each yield changing in the same direction, which was most of the share of the variation at around 81.5%. Slope was the shorter term bonds moving in one direction (1, 2, and 5 year bond) and the longer term bonds (10 and 30 year) ones moving in the opposite direction, which accounted for around 13.4% of the variation. Finally, curvature was when the shortest term and longest term bonds (1 and 30 year) went in the same direction while the other 3 moved in the opposite direction, which only accounted for around 3.3% of the variation. 

## Limitations

This data is limited only to the window from 2007 until now, so a different historical window could show different results. Also, I only analyze how the different yields move, not looking at how much they gross or how much they will yield in the future. 
