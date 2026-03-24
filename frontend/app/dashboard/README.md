# Test Dashboard Usage Guide

## Overview

The dashboard can be accessed in a local or deployed environment by adding ```/dashboard``` to the end of the URL (i.e. ```localhost:8003/dasboard```). It is used to run, view, and compare test results. All of the test runs in the ```automation_testing/reports/``` directory are displayed in the order of when they were run (most recent first). Each test run is displayed as a card with a number, timestamp, and overall metrics. The BERTScore F1 is the number in the top right.

---

## Running Tests

Tests can be run directly with the ```automation_testing/run_tests.py``` script, or by clicking the "Start Test Run" button in the dashboard. **Note:** with a large goldset, the "Start Test Run" may timeout, whereas running the script directly won't. To view progress, you can look at the ```preds.jsonl``` file in your newly created test directory. The file will populate line by line as each test case is run. Once all test cases a run, a report is generated.

---

## Viewing Results

Once a new test run is completed you can view it in the dashboard. If you ran the script yourself, you'll have to manually refresh the page. If you used the "Start Test Run" button, the page will automatically refresh when the test is complete. Click "View Results" on a test to view an informative window.

The overall metrics from the report are displayed at the top. Then, each test case is displayed. Use the filter or search to narrow down what's visible. Note the transformed queries are also displayed. Hover over the retrieved documents to view more information about them - i.e. URL, tier, score, etc.

---

## Comparing Results

Clicking "Compare Mode" in the dashboard will allow you to compare the results of two test runs. Click "Select for Compare" on two tests, then "Compare Selected" at the top to view the popup window. This shows the difference in scores for each test - for both the overview and by test case. The answer for each test case is also displayed for comparision. Close the window and click "Cancel Compare" to enter the normal mode again.