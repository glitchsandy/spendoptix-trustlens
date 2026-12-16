# SpendOptix inventory review

[Read the two-page review](SpendOptix_Analysis.pdf) · [Cleaned inventory](data/cleaned_inventory.csv) · [Five priorities](data/top_5_issues.csv) · [Publisher checks](evidence/publisher_verification.csv)

## Try the planner

Download this repository as a ZIP, extract it and open index.html in a browser. No installation or server is needed. The prototype embeds the sample data. Source links require internet access.

The default brief returns three conditional options and no confirmed matches. Click a publisher for missing evidence. Set the floor limit to ₹60 to test the strict price filter. Reset the brief, then open the TV9 example to explore audience overlap.

Category and device fit are working assumptions. Changing geography, age or gender changes the evidence required. There are no placement-level counts for these filters. Public seller declarations do not confirm a live deal.

## Reproduce the checks

Open SpendOptix_Inventory_Analysis.ipynb in Google Colab in a fresh session. Run in order. Upload both data/raw_inventory.csv and data/audience_data.csv at the first prompt. When prompted later, select evidence/ndtv_ads.txt and then evidence/bhaskar_app_ads.txt. The NDTV text is a browser copy because Colab received an access denial. If the live request fails, continue with the saved text.

The evidence folder includes parsed snapshots. The publisher summary adds source links to the notebook findings. Original fields remain in the cleaned CSV. Group names flag related records for review. Reach is not additive.

I used ChatGPT for Python, research, the write-up and the standalone prototype. Claude provided a second audit and started an earlier UI draft.
