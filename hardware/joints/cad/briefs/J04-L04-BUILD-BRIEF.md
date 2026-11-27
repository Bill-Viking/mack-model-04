# Mack’s compact direct-knee leg

**Design decision · 27 November 2026.** Bill chose a direct knee for the next leg and gave the compact silhouette priority over keeping the existing motor. Keep 55 mm from the table to the underside of the clock shell at standing height. The first prototype milestone is the tethered walker. Test one loaded leg on a fixture first.

### How much room do we have?

| At the 55 mm stance | Previous direct leg | Aim for this leg |
| --- | ---: | ---: |
| Outside width across both hips | 158.5 mm | About 100 mm |
| Visible base below the clock shell | 27 mm | About 15 mm |
| Lowest shank part relative to the floor | 1.07 mm below | At least 1.5 mm above |

The width and base aims come from the [build-target picture](../../../../concepts/raycue-build-target.png). With an 80 mm wide shell and symmetric hips, the 100 mm aim leaves 10 mm past each shell side for the assembled hip. The previous leg projects 39.25 mm per side. Bringing it in means recovering about 29 mm on each side, including the brackets and shaft ends.

The old base uses 3 mm and 2 mm plates with 1 mm of space on either side of a 20 mm high hip-spread motor. With that stack, a 15 mm base leaves just 8 mm of motor height. A motor that keeps the 20 mm height needs a different arrangement. If recessing it into the clock, measure the available pocket, mounting points and cable exit first. The outer shell dimensions give no interior clearance.

### What to model first

1. Draw a front section through the clock, base and widest hip. Start with the 10 mm side allowance. Include the motor case, output boss, opposite bearing, bracket, fastener heads and wire exit. Label an assumed motor envelope separately from any motor backed by a drawing. Give the side view the same treatment at the knee.
2. Put the output axis of the knee motor on the knee pivot. Start with the case carried by the shank and the output attached to the thigh. Relieve or relocate the carrier plate where it crosses the thigh, then shorten or shape the shank end so the foot reaches the table first. Re-solve the 55 mm stance after each geometry change.
3. At stance, measure outside hip width, visible base height and minimum floor clearance across all non-foot solids. Check all four mirrored legs. Use the roller’s *lowest rim point* for each ground contact. Report the tested range of motion and the first limiting pair. The prior carrier and thigh overlapped by 32.8 mm³ per leg.
4. With the supporting feet fixed, solve a body shift before each foot lift. Aim for at least 5 mm from the projected center of mass to the nearest edge of the three-foot support triangle. Solve the three vertical reactions from weight and moment balance, then calculate joint torque for those reactions. Record the mass assumptions. Check available motor torque at the intended supply voltage and sustainable duty before selecting hardware.

### What earns a one-leg bench build?

A dimensioned section with a plausible motor and mounting arrangement, a solved 55 mm stance with zero carrier/thigh overlap and at least 1.5 mm of non-foot floor clearance, and an estimate of the worst supported-leg load. A measured shell pocket is needed if the design uses one. The fixture can then test a loaded bend and hold while watching for foot-first contact, bracket flex, motor current and temperature.

Use the [L04 targets](../j04-l04.compact-direct.targets.json), [previous parameters](../j04-l03.base-short.json) and [L03 review](J04-L03-REVIEW-BRIEF-VERDICT.md). Keep L03 as the comparison. Save the new direct-knee geometry, viewer and measured results under L04.
