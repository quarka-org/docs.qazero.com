# QA ZERO v3.X Release Notes

*The date shown is a reference. The actual timing may vary depending on the environment.*  


## 3.3.0.0 — 2026-12-14

### New features

- **Redesigned dashboard**  
  See your site's traffic, month-to-date results, and end-of-month projections in one place.

- **Save AI Assistant results as HTML reports**  
  Assistants that support report export can save their results as HTML files.

- **Dedicated menu for AI Reports**  
  Open AI Reports directly from the sidebar. You can customize the prompts used to generate reports for each site.

### Improvements and fixes

- **Expanded analysis options for AI Assistants**  
  Supported assistants can break down results by day of the week, time of day, or acquisition channel, filter by page URL or title, and use a date range selected in advance.

- **Measurement settings consolidated under Settings → Measurement**  
  Review settings such as cookie usage and how visitors are counted. You can also configure which sites can count visits from the same person as visits from a single visitor.

- **Choose which dataLayer events and fields to record**  
  WordPress administrators on the QA ZERO installation can specify which event names and fields to record under Settings → Measurement → Optional settings.

- **Updated new and returning visitor detection and acquisition channel classification**  
  Traffic from generative AI services now appears under **AI Referral**. Report figures may differ before and after the update because of these changes.

- **Improved heatmap display**  
  Fixed an issue that caused heatmaps to keep expanding vertically on phones and tablets. You can also copy a Live View URL and open it in another browser.

- **Redesigned date range picker**  
  The selected date range takes effect when you click **Apply**.

- Additional security, display, and data processing improvements and fixes.

---

## 3.2.1.1 / 3.2.0.1 — 2026-11-02

### Security fixes

Applied security fixes.

---

## 3.2.1.0 — 2026-10-05

### New Features

- Goal tracking using dataLayer values  
  Values sent to the dataLayer on tracked pages can now be collected and used to determine goal completions.

### Improvements and Fixes

- Additional date range options  
  Added “Last 28 Days” and “Last 90 Days” for quick date range selection.  

- Session replay improvements  
  Fixed issues with thumbnail retrieval and the display of new and returning visitors in historical data.

- Improved data processing stability  
  Revised date range handling for goal aggregation and error handling when page HTML could not be retrieved.

- Cookie consent banner improvements  
  Improved and corrected tracking processes used with cookie consent banners.

- Improved assistant infrastructure  
  Improved internal processing to support assistants offering a wider range of analyses in the future.

- Other updates include security enhancements and improvements and fixes to settings screens, Japanese translations, and license activation.

---

## 3.1.7.0 — 2026-07-29

### Improvements and Fixes

- Updated chart displays  
  Revised chart displays across the analytics screens to make data easier to review.

- Improved date range selection  
  Updated the calendar design and controls to make it easier to navigate by week or month and select a date range.

- Improved data table displays  
  Adjusted total rows, selected-row styling, and other display details to make data easier to review.

- Improved traffic source identification  
  Revised the handling of search engines and UTM parameters so that traffic sources are classified more appropriately.

- Made additional improvements to data processing and display behavior, enhancing stability and processing accuracy.

---

## 3.1.2.3 — 2026-05-14

### Improvements & Fixes

- Enhanced AI Report  
  Goal lists can now be included in AI prompts.  
  Ad report fields and labels have been refined for better usability.

- Redesigned data tables  
  The toolbar has been simplified, and column visibility can now be toggled.  

- Unified UTM parameter labels  
  Labels are now consistent across analytics screens and AI reports, making comparisons easier.

- Improved ad traffic display  
  The handling of "no referrer" entries has been revised for clearer output.

- Improved search engine detection  
  Fixed an issue where organic traffic was not classified correctly in some cases.

- Fixed campaign-based aggregation  
  Fixed an issue where some aggregated data was displayed incorrectly.

- Minor improvements to translations and UI display

---

## 3.1.0.0 — 2026-04-16

### Improvements & Fixes

- Realtime screen redesign  
  See current activity more intuitively.
- Improved site switching  
  Switch between target sites easily from a select box.
- Assistant conversation screen redesign  
  A more comfortable conversation experience.
- Consolidated measurement-related settings into the Settings page  
  Authorized users can now configure them directly from the admin screen.
- Faster heatmap cache generation  
  Reduced wait time before display.
- Various minor bug fixes.

### Service Stability

- Enhanced anomaly detection  
  Strengthened mechanisms for early issue detection, including communication status checks.

---

## 3.0.1.0 — 2026-02-24

- Improved heatmap rendering performance
- Minor bug fixes

## 3.0.0.0 — 2025-11-01

- REST API, MCP has opened
