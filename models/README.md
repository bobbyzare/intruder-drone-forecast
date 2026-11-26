# Drone models

From [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie), commit `370c43965323c0944b433b202aac5058b5f907a9`.
The two drones are included in `mujoco_menagerie/` (each with its own `LICENSE`: Crazyflie 2 MIT, Skydio X2 Apache 2.0), so nothing to download.
To fetch them again from the source:

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/google-deepmind/mujoco_menagerie.git models/mujoco_menagerie
git -C models/mujoco_menagerie sparse-checkout set skydio_x2 bitcraze_crazyflie_2
```

| Drone | Mass | Controls | Role |
|---|---|---|---|
| Skydio X2 (`skydio_x2/x2.xml`) | 1.325 kg | 4 rotor thrusts, 0–13 N each | Main intruder |
| Crazyflie 2 (`bitcraze_crazyflie_2/cf2.xml`) | 0.027 kg | total thrust + 3 moments | Unseen drone type for testing |

Fly them yourself: `python src/view_drones.py` (`--drone x2` or `--drone cf2` for one; `--selftest` checks the flight controller without a window).
