
# Employee Insights Dashboard

Login:
username: testuser
password: Test123

## Intentional Bug

Location:
VirtualizedGrid.jsx

Bug:
Scroll calculation does not include buffer rows which may cause blank gaps during fast scrolling.

Reason:
Demonstrates virtualization edge-case bug common in high-performance lists.
