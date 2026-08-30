# Topography and Head Screening

The governing rule is simple:

> **terrain drop is not project head**

A river can lose substantial elevation over a reach without that drop being technically, legally, environmentally or economically developable.

The proper sequence is:

**official basin → connected hydrography → verified reach/direction → elevation profile → constraints/logistics → project concept → hydraulic head**

HRDEM/other official elevation can support terrain screening, but `project_gross_head_m` and `project_net_head_m` remain null until a defined intake/conveyance/powerhouse concept exists.

The application also blocks automatic `Q × H × η → MW` calculations from incomplete screening data.
