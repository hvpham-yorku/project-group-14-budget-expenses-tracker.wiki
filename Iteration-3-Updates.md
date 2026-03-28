## Iteration 3 Highlights

### Major Behaviour Changes:
- Added a more flexible housing option in the York Cost Estimator so users can now enter their own monthly rent and how many months they’ll be staying if they are living off-campus.
- Added a Shared Expenses / Pay Me Back feature so users can keep track of money other people owe them and mark it as paid later.
- Cleaned up the spending-related features by moving them off the main dashboard so the dashboard is less crowded and easier to understand.
- Added more faculties and programs to the York Cost Estimator so tuition estimates are more accurate.
- Improved how different parts of the app update after changes, so totals and expense-related views refresh more reliably.

### Major Source Code:
- Refactored the dashboard so it mainly shows the core financial overview instead of trying to hold too many features at once.
- Added a separate Spending Overview page for more detailed spending-related content.
- Updated the York Cost Estimator logic to support both York residence options and custom apartment/off-campus rent calculations.
- Refactored the Shared Expenses logic so that marking an expense as paid also updates the related expense information properly.
- Expanded the tuition data file to include more faculties and programs.

### Summary
Iteration 3 focused a lot on making the app more realistic and more useful for students. The biggest changes were the flexible housing estimator, the shared expenses feature, the expansion of tuition data, and cleaning up the dashboard by separating detailed spending features into their own section.



###Updated Architecture Diagram
<img width="2012" height="789" alt="ArchitectureDiagrameecs2311iTER3updated drawio" src="https://github.com/user-attachments/assets/ec5a43f5-da80-46de-9a11-38a65af2dd09" />

