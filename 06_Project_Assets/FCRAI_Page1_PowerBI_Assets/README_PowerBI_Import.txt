FCRAI - PAGE 1 DESIGN ASSETS FOR POWER BI
=======================================
All files supplied as standalone PNGs. Optional SVG versions of icons included.

WHAT TO INSERT IN POWER BI
--------------------------
1) In Power BI Desktop, open Page 1 -> Format page -> Canvas background -> Image.
   Select FCRAI_Page1_Layout_With_Logo_1600x900.png.
   Image fit: Fit; Transparency: 0%; canvas page size: 16:9.
   If you prefer inserting the logo separately, use FCRAI_Page1_Layout_Background_1600x900.png.
2) Set the native Power BI chart/card visual backgrounds to transparent if you use the layout background.
   Position them inside the white panels, below the blue section header bars.
3) Add Power BI text boxes over the blue header strips and the blank navigation button shapes.
4) Use Insert -> Image to place individual FCRAI_Icon_*_Blue.png or _Gold.png files. Use white icons over navy headers.
5) Keep KPI figures, charts, filter interactions, and labels as native Power BI visuals, not flattened screenshots.

BACKGROUND FILES
----------------
FCRAI_Page1_Clean_Background_1600x900.png: full-page blue/gold design without panels.
FCRAI_Page1_Layout_Background_1600x900.png: pre-positioned blank panels and navigation shapes.
FCRAI_Page1_Layout_With_Logo_1600x900.png: same pre-positioned panels with the supplied original logo.

OTHER FILES
-----------
FastCash_Original_Logo.png: user's original brand image; keep original proportions.
FCRAI_Header_Background_1600x99.png: standalone top header.
FCRAI_Sidebar_Background_200x802.png: standalone left panel artwork.
FCRAI_Nav_Button_*.png: active/inactive navigation tabs without text.
FCRAI_KPI_Card_*.png: KPI decorative blank panels without text/data.
FCRAI_Icon_*_Blue/Gold/White.png: individual icons with transparent backgrounds.
FCRAI_Icon_*_Blue/Gold/White.svg: scalable vector versions of icons.

PAGE 1 CONTENT ACCORDING TO DATA MODEL DOCUMENTATION
-----------------------------------------------------
Cards: Total Applications, Total Hired, Hiring Rate
Charts: Monthly Application Trend, Recruitment Status Distribution, Applications by Branch
Slicers: Year, Month, Branch

REPORTING NOTE
--------------
The image-generated mockup is only a visual reference. Some numbers illustrated there
are invented or inconsistent with one another; do not copy those values. Use Power BI
measures and checked calculations. In particular, Total Hired grouped by application
month counts hired applications from that application cohort, not hires that
actually occurred in that month.
