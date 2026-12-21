# Hi, I'm Anirudha

**Engineer working across software, data, cloud, security and space systems, based in Luxembourg.**

- **Now:** Solutions Engineering Intern at SES, and MSc student in Space Technologies and Business at the University of Luxembourg
- **Before:** Engineer at LTIMindtree, then a research internship at SnT, University of Luxembourg, on machine learning for satellite signal processing and attitude determination
- **Certified:** AWS (Professional), Microsoft Azure (Expert, including AI and data science), ServiceNow (Foundations)
- **Website:** [aniruddha-navale.github.io](https://aniruddha-navale.github.io)
- **Contact:** [LinkedIn](https://www.linkedin.com/in/aniruddha-navale)

## Start here

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/aniruddha-navale/space-gizmo-cubesat"><img src="https://github.com/aniruddha-navale/aniruddha-navale/raw/main/assets/gizmo.jpg" alt="Gizmo CubeSat parts on a lab bench" width="100%"></a><br><b><a href="https://github.com/aniruddha-navale/space-gizmo-cubesat">Gizmo, a CubeSat that points itself</a></b><br>Reaction wheel, Raspberry Pi and Simulink in a 3D-printed 1U frame. Built by a team of two</td>
<td width="33%" valign="top"><a href="https://github.com/aniruddha-navale/space-orbit-pass-predictor"><img src="https://github.com/aniruddha-navale/space-orbit-pass-predictor/raw/main/docs/live/ground_track.png" alt="Map of the ISS ground track" width="100%"></a><br><b><a href="https://github.com/aniruddha-navale/space-orbit-pass-predictor">Satellite pass predictor</a></b><br>ISS track over Luxembourg, refreshed every day by GitHub Actions</td>
<td width="33%" valign="top"><a href="https://github.com/aniruddha-navale/av-motion-planning-control"><img src="https://github.com/aniruddha-navale/aniruddha-navale/raw/main/assets/car-path.png" alt="Planned path around parked and slow cars" width="100%"></a><br><b><a href="https://github.com/aniruddha-navale/av-motion-planning-control">Motion planning for a car</a></b><br>Overtakes parked and slow cars in simulation</td>
</tr>
</table>

## Pick your field

| If you are hiring for | Look at |
| --- | --- |
| Space and satellite systems | [space-gizmo-cubesat](https://github.com/aniruddha-navale/space-gizmo-cubesat), [space-satlink-budget](https://github.com/aniruddha-navale/space-satlink-budget) |
| Robotics and autonomous driving | [av-sensor-fusion-tracking](https://github.com/aniruddha-navale/av-sensor-fusion-tracking), [av-vla-driving-agent](https://github.com/aniruddha-navale/av-vla-driving-agent) |
| Data and research | [bio-microbiome-diversity-workflow](https://github.com/aniruddha-navale/bio-microbiome-diversity-workflow), [av-radar-4d-pointcloud](https://github.com/aniruddha-navale/av-radar-4d-pointcloud) |
| Software and web | [speakappv7](https://github.com/aniruddha-navale/speakappv7), [cloud-satellite-pass-api](https://github.com/aniruddha-navale/cloud-satellite-pass-api) |
| Security | [security-engineer-challenge](https://github.com/aniruddha-navale/security-engineer-challenge) |
| Cloud and platform | [cloud-satellite-pass-api](https://github.com/aniruddha-navale/cloud-satellite-pass-api) |

## Skills

| Area | Tools |
| --- | --- |
| Programming | Python, C++, JavaScript, SQL, Bash, MATLAB/Simulink |
| Data and AI | pandas, NumPy, SciPy, scikit-learn, Snakemake, Power BI |
| Space and robotics | Orbit prediction, link budgets, attitude control, sensor fusion, ROS 2 |
| Software | REST APIs, FastAPI, Node.js, PostgreSQL, automated testing |
| Cloud and infrastructure | AWS, Azure, Docker, Kubernetes, Terraform, Linux |
| Security | Detection engineering, identity and access management, Splunk |
| IT and business tools | ServiceNow, Jira, Confluence, Power Automate |

# All projects

**Jump to:** [Space](#space) | [Autonomous driving](#autonomous-driving) | [Cloud and DevOps](#cloud-and-devops) | [Cybersecurity](#cybersecurity) | [Data and bio](#data-and-bio) | [Apps](#apps)

## Space

| Project | What it does | Key result | Built with | Skills shown | Tests |
| --- | --- | --- | --- | --- | --- |
| [space-gizmo-cubesat](https://github.com/aniruddha-navale/space-gizmo-cubesat) | 1U CubeSat demonstrator that turns itself with a reaction wheel. Team of two | Turns to a commanded heading and holds it | Simulink, Raspberry Pi, 3D printing, Python | Attitude control, hardware integration | Lab tested |
| [space-orbit-pass-predictor](https://github.com/aniruddha-navale/space-orbit-pass-predictor) | Predicts when a satellite is visible from a ground station | Pass times within 1 s of Skyfield | Python, SGP4 | Orbital mechanics, validation | [![CI](https://github.com/aniruddha-navale/space-orbit-pass-predictor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/space-orbit-pass-predictor/actions/workflows/ci.yml) |
| [space-satlink-budget](https://github.com/aniruddha-navale/space-satlink-budget) | Calculates a satellite link budget with rain and atmospheric losses | 6.25 dB margin at 99.9% availability in the Ku-band example | Python, ITU-R models | RF and satellite communications | [![CI](https://github.com/aniruddha-navale/space-satlink-budget/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/space-satlink-budget/actions/workflows/ci.yml) |

## Autonomous driving

These projects run on simulated data.

| Project | What it does | Key result | Built with | Skills shown | Tests |
| --- | --- | --- | --- | --- | --- |
| [av-sensor-fusion-tracking](https://github.com/aniruddha-navale/av-sensor-fusion-tracking) | Tracks objects by combining camera, LiDAR and radar | Adding radar cuts position error by 23% | C++17, Eigen, ROS 2 | Sensor fusion, Kalman filters | [![CI](https://github.com/aniruddha-navale/av-sensor-fusion-tracking/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/av-sensor-fusion-tracking/actions/workflows/ci.yml) |
| [av-motion-planning-control](https://github.com/aniruddha-navale/av-motion-planning-control) | Plans a path and steers a car along it, comparing four controllers | 0.8 cm RMS tracking error at 8 m/s with MPC | C++17, Python, OSQP | Motion planning, control | [![CI](https://github.com/aniruddha-navale/av-motion-planning-control/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/av-motion-planning-control/actions/workflows/ci.yml) |
| [av-vla-driving-agent](https://github.com/aniruddha-navale/av-vla-driving-agent) | Turns camera frames and instructions into driving actions, with a safety shield | No collisions in 80 shielded runs, using a scripted model | Python, highway-env | Vision-language models, AI safety | [![CI](https://github.com/aniruddha-navale/av-vla-driving-agent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/av-vla-driving-agent/actions/workflows/ci.yml) |
| [av-radar-4d-pointcloud](https://github.com/aniruddha-navale/av-radar-4d-pointcloud) | Finds moving objects and their speed in 4D radar scans | Own speed measured to 0.037 m/s | Python | Radar processing, clustering | [![CI](https://github.com/aniruddha-navale/av-radar-4d-pointcloud/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/av-radar-4d-pointcloud/actions/workflows/ci.yml) |

## Cloud and DevOps

| Project | What it does | Key result | Built with | Skills shown | Tests |
| --- | --- | --- | --- | --- | --- |
| [cloud-satellite-pass-api](https://github.com/aniruddha-navale/cloud-satellite-pass-api) | Serves satellite pass predictions as a REST API | Tested, scanned and validated on every push | FastAPI, Docker, Helm, Terraform | Kubernetes, Azure, CI/CD, security | [![CI](https://github.com/aniruddha-navale/cloud-satellite-pass-api/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/cloud-satellite-pass-api/actions/workflows/ci.yml) |

## Cybersecurity

| Project | What it does | Key result | Built with | Skills shown | Tests |
| --- | --- | --- | --- | --- | --- |
| [security-engineer-challenge](https://github.com/aniruddha-navale/security-engineer-challenge) | Finds payment card numbers leaked into application logs and sends masked alerts | One alert per leak instead of one per log line | Python, YAML, Buildkite | Detection engineering, PCI DSS, MITRE ATT&CK | [![CI](https://github.com/aniruddha-navale/security-engineer-challenge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/security-engineer-challenge/actions/workflows/ci.yml) |

## Data and bio

| Project | What it does | Key result | Built with | Skills shown | Tests |
| --- | --- | --- | --- | --- | --- |
| [bio-microbiome-diversity-workflow](https://github.com/aniruddha-navale/bio-microbiome-diversity-workflow) | Reproducible microbiome diversity analysis on a public dataset | Shows clear differences between habitats (p = 0.001) | Python, Snakemake, Docker | Statistics, data pipelines | [![CI](https://github.com/aniruddha-navale/bio-microbiome-diversity-workflow/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aniruddha-navale/bio-microbiome-diversity-workflow/actions/workflows/ci.yml) |

## Apps

| Project | What it does | Status | Built with | Skills shown |
| --- | --- | --- | --- | --- |
| [speakappv7](https://github.com/aniruddha-navale/speakappv7) | Conference Q&A app: attendees scan a QR code and speak from their phone | Latest version | Node.js, WebRTC, Socket.IO | Real-time audio, full stack |
| [SpeakAppv6](https://github.com/aniruddha-navale/SpeakAppv6) | Earlier version of SpeakApp | Replaced by v7 | Node.js, WebRTC, Socket.IO | Real-time audio, full stack |
| [ani](https://github.com/aniruddha-navale/ani) | Early SpeakApp prototype, built with [tusharyadav03](https://github.com/tusharyadav03) | Prototype | Node.js, PostgreSQL | Databases, teamwork |
