# Healthcare Dashboard

[Open the live demo](https://healthcare-dashboard.apoorvdarshan.com) to explore sample patient records. Select a patient to see their blood pressure history, latest vital signs, diagnoses, and lab results together.

Built as a frontend development assessment for **Coalition Technologies**. The dashboard uses test data. Lab download buttons display a demo alert; they don't retrieve files.

![Patient list alongside a blood pressure chart, vital signs, and the selected patient's profile](assets/screenshot.png)

## Try it locally

Clone the repository and open `index.html` in your browser. No package installation or build step is required.

```sh
git clone https://github.com/apoorvdarshan/healthcare-dashboard.git
cd healthcare-dashboard
```

1. Choose a different name under **Patients**. The profile, diagnosis history, vital signs, and lab results update together.
2. Under **Blood Pressure**, switch from **Last 6 months** to **Last 3 months** to compare the systolic and diastolic trends over a shorter period.
3. Narrow the window to see the three-column layout stack into a single column.

The page loads Chart.js from jsDelivr and Manrope from Google Fonts. Keep an internet connection for the chart and font, even when viewing saved records.

## How the dashboard loads records

[The dashboard script](script.js) shows a [saved copy of the test data](patients-data.js) first, then requests fresh records from the [Coalition Technologies test API](https://fedskillstest.coalitiontechnologies.workers.dev) using HTTP Basic authentication.

| On page load | What you see |
| --- | --- |
| The API returns changed records within 8 seconds | The dashboard updates and keeps your selection if the same name is present. |
| The refresh times out, fails, or returns unusable data | The saved records stay on screen. |
| No saved records are available | A loading screen appears while the dashboard waits for the API, followed by the records or an error. |

The interface uses HTML, CSS Grid and Flexbox, and vanilla JavaScript. The browser handles authentication directly, so keep this setup limited to test data and demo credentials.
