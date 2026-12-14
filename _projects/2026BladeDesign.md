---
layout: project
title: Wind Turbine Blade Design
description: Blade design, modeling, and wind tunnel testing
technologies: [Python, MATLAB, XFOIL, Wind Tunnel Testing]
image: /assets/images/bladeCover.png
imagealt: Measured power curves for the wind turbine at 4, 4.6, and 5 m/s
---

**Overview.** In MAE 4272 (Fluids and Heat Transfer Lab), my four-person team designed, modeled, and tested a small three-blade wind turbine. The goal was to maximize power at the mean wind speed of a Weibull wind distribution (4.6 m/s), using a NACA 4412 airfoil at a tip speed ratio of about 6. Constraints included a 6 in blade on a 1 in hub, an operating speed below 2,000 rpm, a free-spin speed under 3,500 rpm, a structural factor of safety of at least 3, and a 2 W limit on the torque brake used for testing.

**Design process.** I helped build the design workflow around a Python script that generated the blade geometry (chord, quarter-chord, and pitch at 20 stations along the span) from a few parameters. We chose a gentle linear taper from a 2 in root chord to a 1 in tip chord, because earlier CFD work showed most of the lift and torque is produced near the tip. Pitch was set from the local inflow angle minus an 8° design angle of attack, chosen just below peak lift-to-drag to avoid the separation we saw in earlier CFD. We then ran the geometry through a MATLAB blade element model using XFOIL airfoil data (Re = 50,000). It predicted a peak-torque operating point of about 1,418 rpm and a free-spin speed of roughly 2,600 rpm, and a cantilever-beam stress check gave a factor of safety well above 3.

**Testing and results.** In the wind tunnel we first ran a free-spin test, then stepped up the brake load at 4, 4.6, and 5 m/s, recording rpm and torque at each step and computing power as P = τω. At 4.6 m/s the turbine peaked at **2.04 W at 1,401 rpm**, a tip speed ratio of 5.67. The model predicted the peak-power rpm to within 1.2%, but the 1.34 W it reported was about 52% below the measured peak. We later found that this number was the power at the model's peak-torque point rather than its peak-power point, and we also believe 3D rotational effects such as stall delay raised the real performance beyond what 2D airfoil data predicts. The blade showed no noticeable vibration or damage. The 5 m/s test had to be stopped early when the brake hit its thermal limit, and the main lesson was to treat the brake's 2 W limit as a design constraint in the next iteration.

**My contribution.** I worked on a team of four across the full design, modeling, and testing cycle. My work included the geometry-generation script, running the MATLAB blade element model, and collecting and analyzing wind tunnel data for the power curves and tip speed ratio.

<img src="{{ '/assets/images/bladeCAD.png' | relative_url }}" alt="CAD model of the wind turbine blade, wide at the root and tapering toward the tip" style="max-width:100%; max-height:420px; height:auto; display:block; margin:20px auto 0;" />

*CAD model of the final blade: NACA 4412 section, 6 in span, linear taper from a 2 in root chord to a 1 in tip chord.*

<img src="{{ '/assets/images/bladePowerCurve46.png' | relative_url }}" alt="Power versus rotation rate at 4.6 m/s, peaking at 2.04 W at 1401 rpm" style="max-width:100%; height:auto; margin-top:20px;" />

*Measured power curve at 4.6 m/s: peak of 2.04 W at 1,401 rpm.*

<img src="{{ '/assets/images/bladePowerCurves.png' | relative_url }}" alt="Power curves at 4, 4.6, and 5 meters per second" style="max-width:100%; height:auto; margin-top:20px;" />

*Power curves at 4, 4.6, and 5 m/s (mean ± 1 standard deviation of repeated readings).*

<!-- Optional: upload the report PDF to Google Drive and add a link, like your other projects:
[Full Blade Design Report](YOUR-SHARE-LINK) -->
