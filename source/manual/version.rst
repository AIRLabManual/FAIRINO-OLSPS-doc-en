Version V3.1.0
===================
Date: 2026-12-29

.. toctree::
    :maxdepth: 5


- Optimize the UI interaction of the Model Construction, Workpiece Positioning, and Fine Positioning modules in AIRLab

    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Model Construction

    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Workpiece Positioning

    Path: AIRLab Software Analysis -> Engineering Module Analysis -> Fine Positioning

    Description: To address the problem that similar vision functions have inconsistent entry points and inconsistent operation logic across modules, they are now unified and aligned to the operating specification of the Model Construction module. Capture calculation, vision parameter adjustment, and secondary recognition of historical data share the same entry points and the same workflow. Redundant entry points are removed, and repeated robot motions are reduced.

- Add a custom collision model function for the AIRLab robot system

    Path: AIRLab Software Analysis -> Engineering Module Analysis  -> Import Module

    Description: To address the problem that extended axes, end welding torches, and cameras are only adaptable to fixed models and that collision models are tightly coupled to hardware, parametric geometric model generation for end tools and cameras is added. Collision models and mounting positions are automatically generated from the geometric parameters and the calibration coordinate system entered by the user, making the system compatible with welding torches of different specifications, multiple extended axis models, and cameras; the collision detection algorithm is decoupled from hardware, so that one algorithm serves multiple device combinations.

- Add a stitching error feedback function to AIRLab

    Path: AIRLab Software Analysis → Project Module Analysis → Model Construction
    
    Path: AIRLab Software Analysis → Project Module Analysis → Fine Positioning

    Description: To address the problem that point cloud stitching quality is not visible and users cannot see stitching problems, point cloud stitching error feedback is added. After model construction or fine positioning is executed, stitching quality information is displayed, and an automatic error correction window is provided to help correct stitching errors.
