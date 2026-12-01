# 3 Tx - 3 Rx EMF and Pose Real Dataset
## 1. Data description
### Raw data files
Raw data provided in `[trajectory_name]_data.csv` files - used for calibration, model training, etc.
Format: `Rx1_Tx1 Rx1_Tx2 Rx1_Tx3 Rx2_Tx1 ... Rx3_Tx2 Rx3_Tx3 X Y Z Roll Pitch Yaw`
- 15 Columns:
    - 9 columns: EMF_max on Rx(i) caused by Tx(j)
    - 3 columns: Rx position in **robot coordinates** in **\[mm\]**
    - 3 columns: Roll, Pitch, Yaw of **end-effector in robot's register (NOT of Rx - have to be adjusted with code)** in **\[deg\]**
- 12000 Rows of data:
    - Divided into 3000 / 3000 / 3000 / 3000 rows for 4 different orientations
    - Each 3000 rows: 300 points in trajectory * 10 measurements per point
- Chosen Rx orientations (Euler angles in deg):
    - `[0, 0, 0]`
    - `[0, -10, 0]`
    - `[0, 10, 0]`
    - `[-10, 0, 0]`

### Processed data files
Processed data files are created by calibTx.ipynb.
- `avg_[trajectory_name]_data.csv`:
    - 1200 Rows of data: each row is the average value of a 10-measurement group from raw data file
    - Angle offset (last 3 columns) are already removed
    - These files are the data files used for calibration algorithm
- `std_[trajectory_name]_data.csv`:
    - 1200 Rows of data: each row is the standard deviation of a 10-measurement group from raw data file
    - Angle offset (last 3 columns) are already removed
    - These files can be used for error evaluation


## 2. Hardware description (uncalibrated)
- System origin w.r.t robot coordinates: \[-99.16, 396.19, 95.59\] (mm)
- Tx positions: **\[mm\]**, **\[deg\]**

| | X | Y | Z | roll | pitch | yaw |
| --- | --- | --- | --- | --- | --- | --- |
| Tx1 | -98.93 | 464.80 | 109.91 | 15 | 0 | 0 |
| Tx2 | -29.23 | 360.21 | 101.34 | 0 | -15 | -30 |
| Tx3 | -170.76 | 354.24 | 99.33 | 0 | 15 | 30 |

- Tx radius: 50 (mm)
- Rx initial orientation (normal vectors):

| | norm_vec w.r.t system |
| --- | --- |
| Rx1 | \[0, 1, 0\] |
| Rx2 | \[0, 0, 1\] |
| Rx3 | \[1, 0, 0\] |

- **Robot-mounting offset angles**: \[roll_os, pitch_os, yaw_os\] = \[-178.58, -1.11, 68.01\] (deg)
- Real system: ![alt text](images/hardware.jpg)
    - Red dot: system origin
    - Green dots: Tx centers
    - Arrows: x, y, z directional vectors of system/initial Rx orientation

## 3. **IMPORTANT**: Removing offset from Pose values in data files
- Position offset: subtract all Tx, Rx positions by \[-99.16, 396.19, 95.59\] (mm) (system origin w.r.t robot frame)
- Euler angles offset: implement **Rx_angle_remove_offset.py** code
    - Initial end-effector offset (seen on pendant) when Rx is not tilted: `EX_init, EY_init, EZ_init` should be equal to \[roll_os, pitch_os, yaw_os\] (robot-mounting offset angles) 
    - End-effector angle (seen on pendant) at arbitrary Rx pose: `ori_in = data[:, 12:15] # from CSV file` (N_samples x 3_Ori matrix) (get from .csv data)
    - Actual Rx's Euler angles at said pose: `ori_out` (N_samples x 3_Ori matrix) (use this for further calculations)

## 4. Other details
- Trajectories:
    - **Cylindrical**:\
    ![alt text](images/cyl_traj.png)
    ![alt text](images/cyl_stability.png)
    - **Conical**:\
    ![alt text](images/cone_traj.png)
    ![alt text](images/cone_stability.png)
    - **Grid**:\
    ![alt text](images/grid_traj.png)
    ![alt text](images/grid_stability.png)\
**Note:** The first point in each trajectory always has the highest STD due to robot movement.

- Approximate Tx parameters after calibration (calibrated on cylindrical set - best results): **\[mm\]**, **\[deg\]**

| | X_robot | Y_robot | Z_robot | roll | pitch | yaw |
| --- | --- | --- | --- | --- | --- | --- |
| Tx1 | -103.10 | 466.15 | 111.47 |  17.97 |   3.53 |   0.00 |
| Tx2 |  -26.14 | 354.52 |  90.91 |   1.52 | -37.47 | -30.00 |
| Tx3 | -167.84 | 356.58 | 101.84 | -11.23 |  11.18 |  30.00 |

| | X_system | Y_system | Z_system | roll | pitch | yaw |
| --- | --- | --- | --- | --- | --- | --- |
| Tx1 |  -3.94 |  69.96 | 15.88 |  17.97 |   3.53 |   0.00 |
| Tx2 |  73.02 | -41.67 | -4.68 |   1.52 | -37.47 | -30.00 |
| Tx3 | -68.68 | -39.61 |  6.25 | -11.23 |  11.18 |  30.00 |

Radius: 49.6 (mm)
