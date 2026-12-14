### **Folder containing PDPCR data adapted from Li-Lim and TS2N/TS3N results**

- The adapted datasets are stored in the `data` directory. Folder names approximately correspond to twice the number of tasks. For example, the `100` folder contains instances with approximately 50 tasks.
- Each file represents one instance.
- In each file, each line contains information about one task. Task index `0` represents the depot.

**Field descriptions:**

- `index`: Task index.
- `(x_pickup, y_pickup)`: Coordinates `(x, y)` of the pickup location.
- `(x_dest, y_dest)`: Coordinates `(x, y)` of the destination.
- `process_time`: Time required to process the task (travel time from pickup to destination).
- `robot_required`: Number of robots required to perform the task.


**TS2N and TS3N results**

The TS2N and TS3N results are stored in `solve_log_tabu_analyze.csv`. The important fields are already named in the CSV file.

