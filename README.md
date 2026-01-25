# utl-altair-slc-post-processing-radioss-files-using-openradioss
Altair slc post processing radioss files using openradioss
    %let pgm=utl-altair-slc-post-processing-radioss-files-using-openradioss;

    %stop_submission;

    Altair slc post processing radioss files using openradioss

    Too log to post here, see github
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss

    Create CSV file (only input you need after running interactive simulation.)
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/zug_test3_RSA017.zip

    Plots
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/energy_evolution.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/energybalance.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/energy_evolutionfull.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/plasticwork.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/timestephistory.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/xmomentum.png
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/xmomentumevolve.png

    Negligible Y momentum
    https://github.com/rogerjdeangelis/utl-altair-slc-post-processing-radioss-files-using-openradioss/blob/main/xmomentumzoom.png

    I tried to programatically execute the simulation with the slc calls to openRadioss, but could not create the csv,
    see step 13. I was able to create the csv using the openRadioss gui.

    CONTENTS

      1  openradioss run tensile test
          You need to create this csv file, using interactive openRadioss
          D:\OpenRadioss\model_dir\testrun\zug_test3_RST01.csv
      2  csv to slc dataset
      3  create derived variables  (energy balance, plastic fraction and time step change)
      4  derived dataset
      5  energy evolutiom 1st time
      6  energy evolution over all time
      7  x momentum history
      8  x momentum history evolution
      9  time step
     10  energy balance
     11  plastic work
     12  statistical summary

     13  my attempt to execute the interactive openRadioss simulation programatically


    OpenRadioss Simulation Statistical Summary

    The MEANS Procedure

    Variable            Label                       N            Mean         Std Dev         Minimum         Maximum
    -----------------------------------------------------------------------------------------------------------------
    INTERNAL_ENERGY                              4000     365.0552198     210.2523175               0     665.0000000
    KINETIC_ENERGY                               4000       0.0164698       0.0013097               0       0.0265000
    X_MOMENTUM                                   4000       0.0353944       0.0011854               0       0.0529000
    TIME_STEP                                    4000     0.000267131     0.000028463     0.000196000     0.000284000
    ENERGY_BALANCE      Energy Balance Ratio     3999       0.9999965     0.000609135       0.9915069       1.0059211
    PLASTIC_FRACTION    Plastic Work Fraction    3999       0.9596145       0.1013003               0       0.9969925
    -----------------------------------------------------------------------------------------------------------------


    Final Simulation State (t=40.0)

                   INTERNAL_    KINETIC_                   TIME_     EXTERNAL_    PLASTIC_     ENERGY_    PLASTIC_
    Obs    TIME     ENERGY       ENERGY     X_MOMENTUM      STEP       WORK         WORK       BALANCE    FRACTION

     1      40       665.00         0.02      0.0353      .000196      665.00       663.00     100.0%      99.70%

    /*                                        _ _                _                 _ _        _            _
    / |   ___  _ __   ___ _ __  _ __ __ _  __| (_) ___  ___ ___ | |_ ___ _ __  ___(_) | ___  | |_ ___  ___| |_
    | |  / _ \| `_ \ / _ \ `_ \| `__/ _` |/ _` | |/ _ \/ __/ __|| __/ _ \ `_ \/ __| | |/ _ \ | __/ _ \/ __| __|
    | | | (_) | |_) |  __/ | | | | | (_| | (_| | | (_) \__ \__ \| ||  __/ | | \__ \ | |  __/ | ||  __/\__ \ |_
    |_|  \___/| .__/ \___|_| |_|_|  \__,_|\__,_|_|\___/|___/___/ \__\___|_| |_|___/_|_|\___|  \__\___||___/\__|
              |_|
    */
         Download input
         Tensile Test

         https://openradioss.org/
         https://openradioss.org/models/ /*---example models ---*/

         Run Simulation
         Excellent Tensile example from
         https://www.youtube.com/watch?v=h2vG02TeGGA

         This will create
         "D:\OpenRadioss\model_dir\testrun\zug_test3_RST01.csv"

    /*___                     _              _           _       _                 _
    |___ \    ___ _____   __ | |_ ___    ___| | ___   __| | __ _| |_ __ _ ___  ___| |_
      __) |  / __/ __\ \ / / | __/ _ \  / __| |/ __| / _` |/ _` | __/ _` / __|/ _ \ __|
     / __/  | (__\__ \\ V /  | || (_) | \__ \ | (__ | (_| | (_| | || (_| \__ \  __/ |_
    |_____|  \___|___/ \_/    \__\___/  |___/_|\___| \__,_|\__,_|\__\__,_|___/\___|\__|

    */

    data workx.simout;

     retain simulation "Tensile Test";

     infile 'D:\OpenRadioss\model_dir\testrun\zug_test3_RST01.csv' delimiter = ',' MISSOVER DSD lrecl=384 firstobs=2 ;

      informat
        TIME
        INTERNAL_ENERGY
        KINETIC_ENERGY
        X_MOMENTUM
        Y_MOMENTUM
        Z_MOMENTUM
        MASS
        TIME_STEP
        ROTATION_ENERGY
        EXTERNAL_WORK
        SPRING_ENERGY
        CONTACT_ENERGY
        HOURGLASS_ENERGY
        ELASTIC_CONTACT_ENERGY
        FRICTIONAL_CONTACT_ENERGY
        DAMPING_CONTACT_ENERGY
        PLASTIC_WORK
        ADDED_MASS
        PERCENTAGE_ADDED_MASS
        INLET_MASS
        OUTLET_MASS
        INLET_ENERGY
        OUTLET_ENERGY  best32.;

       input
         time
         INTERNAL_ENERGY
         KINETIC_ENERGY
         X_MOMENTUM
         Y_MOMENTUM
         Z_MOMENTUM
         MASS
         TIME_STEP
         ROTATION_ENERGY
         EXTERNAL_WORK
         SPRING_ENERGY
         CONTACT_ENERGY
         HOURGLASS_ENERGY
         ELASTIC_CONTACT_ENERGY
         FRICTIONAL_CONTACT_ENERGY
         DAMPING_CONTACT_ENERGY
         PLASTIC_WORK
         ADDED_MASS
         PERCENTAGE_ADDED_MASS
         INLET_MASS
         OUTLET_MASS
         INLET_ENERGY
         OUTLET_ENERGY
         ;
      drop  /*--- are not populated  */
        ADDED_MASS
        CONTACT_ENERGY
        DAMPING_CONTACT_ENERGY
        ELASTIC_CONTACT_ENERGY
        FRICTIONAL_CONTACT_ENERGY
        HOURGLASS_ENERGY
        INLET_ENERGY
        INLET_MASS
        MASS
        OUTLET_ENERGY
        OUTLET_MASS
        PERCENTAGE_ADDED_MASS
        ROTATION_ENERGY
        SPRING_ENERGY
        Z_MOMENTUM
        ;
    run;quit;




    /*---
    WORKX.SIMOUT total obs=4,000 24JAN2026:16:11:30

                                      INTERNAL     KINETIC                               TIME      EXTERNAL     PLASTIC
     Obs     simulation      time       ENERGY      ENERGY    Y MOMENTUM  X MOMENTUM     STEP        WORK        WORK

       1    Tensile Test    0.0000     0.00000      0.00000        0         0.0000     .000283      0.0000      0.00000
       2    Tensile Test    0.0102     0.00628      0.01480        0         0.0291     .000283      0.0211      0.00000
       3    Tensile Test    0.0201     0.01240      0.02070        0         0.0410     .000283      0.0331      0.00000
    ....
    3998    Tensile Test      40.0         665      0.0177         0         0.0353     .000196         665          663
    3999    Tensile Test      40.0         665      0.0177         0         0.0353     .000196         665          663
    4000    Tensile Test      40.0         665      0.0177         0         0.0353     .000196         665          663
    ---*/

    /*____                      _             _           _               _                  _       _     _
    |___ /   ___ _ __ ___  __ _| |_ ___    __| | ___ _ __(_)_   _____  __| |__   ____ _ _ __(_) __ _| |__ | | ___  ___
      |_ \  / __| `__/ _ \/ _` | __/ _ \  / _` |/ _ \ `__| \ \ / / _ \/ _` |\ \ / / _` | `__| |/ _` | `_ \| |/ _ \/ __|
     ___) || (__| | |  __/ (_| | ||  __/ | (_| |  __/ |  | |\ V /  __/ (_| | \ V / (_| | |  | | (_| | |_) | |  __/\__ \
    |____/  \___|_|  \___|\__,_|\__\___|  \__,_|\___|_|  |_| \_/ \___|\__,_|  \_/ \__,_|_|  |_|\__,_|_.__/|_|\___||___/

    */

    data workx.RADIOSS_DATA;

        set workx.simout;

        /* Energy balance ratio */
        ENERGY_BALANCE = (INTERNAL_ENERGY + KINETIC_ENERGY) / EXTERNAL_WORK;

        /* Plastic work fraction */
        PLASTIC_FRACTION = PLASTIC_WORK / INTERNAL_ENERGY;

        /* Time step change flag */
        TIME_STEP_CHANGE = dif(TIME_STEP);

        label ENERGY_BALANCE = "Energy Balance Ratio"
              PLASTIC_FRACTION = "Plastic Work Fraction";
    run;

    /*  _      __ _             _       _       _                 _
    | || |    / _(_)_ __   __ _| |   __| | __ _| |_ __ _ ___  ___| |_
    | || |_  | |_| | `_ \ / _` | |  / _` |/ _` | __/ _` / __|/ _ \ __|
    |__   _| |  _| | | | | (_| | | | (_| | (_| | || (_| \__ \  __/ |_
       |_|   |_| |_|_| |_|\__,_|_|  \__,_|\__,_|\__\__,_|___/\___|\__|

    */

    /*---
    WORKX.RADIOSS_DATA total obs=4,000 25JAN2026:10:04:10
                                                                                                                    TIME
                              INTERNAL KINETIC                         TIME   EXTERNAL PLASTIC   ENERGY  PLASTIC    STEP
     Obs  SIMULATION    TIME    ENERGY  ENERGY  X MOMENTUM Y MOMENTUM   STEP     WORK    WORK    BALANCE FRACTION  CHANGE

       1 Tensile Test  0.0000  0.00000  0.00000   0.0000        0     .000283   0.0000  0.00000   .        .          .
       2 Tensile Test  0.0102  0.00628  0.01480   0.0291        0     .000283   0.0211  0.00000  0.99905  0.00000     0
       3 Tensile Test  0.0201  0.01240  0.02070   0.0410        0     .000283   0.0331  0.00000  1.00000  0.00000     0
    ...
    3998 Tensile Test    40.0    665    0.0177    0.0353        0     .000196    665      663    1.00003  0.99699     0
    3999 Tensile Test    40.0    665    0.0177    0.0353        0     .000196    665      663    1.00003  0.99699     0
    4000 Tensile Test    40.0    665    0.0177    0.0353        0     .000196    665      663    1.00003  0.99699     0
    ---*/

    /*___                                     +
    | ___|    ___ _ __   ___ _ __ __ _ _   _ / |
    |___ \   / _ \ `_ \ / _ \ `__/ _` | | | || |
     ___) | |  __/ | | |  __/ | | (_| | |_| || |
    |____/   \___|_| |_|\___|_|  \__, |\__, ||_|
                                 |___/ |___/
    5. Energy Evolution Plot (Multi-Axis):
    */



    %utlfkil(d:/png/energy_evolution.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="energy_evolution";

    /* Energy evolution - using dual Y-axis for different scales */
    proc sgplot data=workx.RADIOSS_DATA(where=(time <= 1)); /* First 1 time unit for clarity */
        title "Energy Evolution - Early Phase (First 1 Time Unit)";
        title2 "Internal vs Kinetic Energy";

        series x=time y=INTERNAL_ENERGY /
               lineattrs=(color=blue thickness=2)
               name="Internal"
               legendlabel="Internal Energy";

        series x=time y=KINETIC_ENERGY /
               lineattrs=(color=red thickness=2)
               y2axis
               name="Kinetic"
               legendlabel="Kinetic Energy";

        series x=time y=PLASTIC_WORK /
               lineattrs=(color=green thickness=2 pattern=shortdash)
               name="Plastic"
               legendlabel="Plastic Work";

        xaxis label="Time" grid;
        yaxis label="Internal Energy & Plastic Work" grid;
        y2axis label="Kinetic Energy";

        keylegend "Internal" "Kinetic" "Plastic" /
                   position=topright across=1;
    run;

    ods graphics off;
    ods _all _ close;
    ods listing;

    /*__                                        __       _ _
     / /_     ___ _ __   ___ _ __ __ _ _   _   / _|_   _| | |
    | `_ \   / _ \ `_ \ / _ \ `__/ _` | | | | | |_| | | | | |
    | (_) | |  __/ | | |  __/ | | (_| | |_| | |  _| |_| | | |
     \___/   \___|_| |_|\___|_|  \__, |\__, | |_|  \__,_|_|_|
                                 |___/ |___/
    */

    %utlfkil(d:/png/energy_evolutionfull.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="energy_evolutionfull";

    /* Full time scale energy plot */
    proc sgplot data=workx.RADIOSS_DATA;
        title "Energy Evolution - Full Simulation (0-40 Time Units)";

        series x=time y=INTERNAL_ENERGY /
               lineattrs=(color=blue thickness=2)
               name="Internal"
               legendlabel="Internal Energy";

        series x=time y=PLASTIC_WORK /
               lineattrs=(color=green thickness=2 pattern=dash)
               name="Plastic"
               legendlabel="Plastic Work";

        xaxis label="Time" grid values=(0 to 40 by 5);
        yaxis label="Energy" grid;

        keylegend "Internal" "Plastic" / position=topright;
    run;

    ods graphics off;
    ods _all _ close;
    ods listing;

    /*____                                        _                    _     _     _
    |___  |  _ __ ___   ___  _ __ ___   ___ _ __ | |_ _   _ _ __ ___  | |__ (_)___| |_
       / /  | `_ ` _ \ / _ \| `_ ` _ \ / _ \ `_ \| __| | | | `_ ` _ \ | `_ \| / __| __|
      / /   | | | | | | (_) | | | | | |  __/ | | | |_| |_| | | | | | || | | | \__ \ |_
     /_/    |_| |_| |_|\___/|_| |_| |_|\___|_| |_|\__|\__,_|_| |_| |_||_| |_|_|___/\__|

    7. Momentum History Plot
    */


    %utlfkil(d:/png/xmomentum.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="xmomentum.png";

    /* Full time scale energy plot */
    proc sgplot data=workx.RADIOSS_DATA;
        title "Energy Evolution - Full Simulation (0-40 Time Units)";

        series x=time y=INTERNAL_ENERGY /
               lineattrs=(color=blue thickness=2)
               name="Internal"
               legendlabel="Internal Energy";

        series x=time y=PLASTIC_WORK /
               lineattrs=(color=green thickness=2 pattern=dash)
               name="Plastic"
               legendlabel="Plastic Work";

        xaxis label="Time" grid values=(0 to 40 by 5);
        yaxis label="Energy" grid;

        keylegend "Internal" "Plastic" / position=topright;
    run;

    ods graphics off;
    ods _all_ close;
    ods listing;



    /*___                                              _                                    _
     ( _ )  __  ___ __ ___   ___  _ __ ___   ___ _ __ | |_ _   _ _ __ ___    _____   _____ | |_   _____
     / _ \  \ \/ / `_ ` _ \ / _ \| `_ ` _ \ / _ \ `_ \| __| | | | `_ ` _ \  / _ \ \ / / _ \| \ \ / / _ \
    | (_) |  >  <| | | | | | (_) | | | | | |  __/ | | | |_| |_| | | | | | ||  __/\ V / (_) | |\ V /  __/
     \___/  /_/\_\_| |_| |_|\___/|_| |_| |_|\___|_| |_|\__|\__,_|_| |_| |_| \___| \_/ \___/|_| \_/ \___|

    */

    %utlfkil(d:/png/xmomentumevolve.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="xmomentumevolve.png";

    /* X-Momentum plot */
    proc sgplot data=workx.RADIOSS_DATA;
        title "X-Momentum Evolution";
        title2 "Primary Direction Impulse";

        series x=time y=X_MOMENTUM /
               lineattrs=(color=darkblue thickness=2)
               markerattrs=(color=darkblue symbol=circlefilled size=5);


        refline 0.0529 / axis=y label="Peak (0.0529)"
                         lineattrs=(color=red pattern=dash);
        refline 0.0353 / axis=y label="Steady State (0.0353)"
                         lineattrs=(color=green pattern=dash);

        xaxis label="Time" grid;
        yaxis label="X-Momentum" grid;
    run;

    ods graphics off;
    ods _all_ close;
    ods listing;


    /*___    _   _                     _
     / _ \  | |_(_)_ __ ___   ___  ___| |_ ___ _ __
    | (_) | | __| | `_ ` _ \ / _ \/ __| __/ _ \ `_ \
     \__, | | |_| | | | | | |  __/\__ \ ||  __/ |_) |
       /_/   \__|_|_| |_| |_|\___||___/\__\___| .__/
                                              |_|
    9. Time Step Evolution Plot:
    */


    %utlfkil(d:/png/timestephistory.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="timestephistory.png";


    /* Time step history with change detection */
    proc sgplot data=workx.RADIOSS_DATA;
        title "Time Step Evolution";
        title2 "Solver Adaptation to Simulation Complexity";

        /* Use scatter for better visibility of changes */
        scatter x=time y=TIME_STEP /
                markerattrs=(color=purple symbol=circle size=5);

        /* Smooth line through the points */
        pbspline x=time y=TIME_STEP /
                 lineattrs=(color=purple thickness=2)
                 nomarkers;

        xaxis label="Time" grid;
        yaxis label="Time Step"
              type=log /* Log scale often helpful for time step */
              logbase=10
              logstyle=linear
              grid;

        inset "Initial Time Step: 0.000283"
              "Final Time Step: 0.000196"
              "Reduction: 30.7%" /
              position=topright border;
    run;

    ods graphics off;
    ods _all_ close;
    ods listing;

    /*  ___                                     _           _
    / |/ _ \    ___ _ __   ___ _ __ __ _ _   _ | |__   __ _| | __ _ _ __   ___ ___
    | | | | |  / _ \ `_ \ / _ \ `__/ _` | | | || `_ \ / _` | |/ _` | `_ \ / __/ _ \
    | | |_| | |  __/ | | |  __/ | | (_| | |_| || |_) | (_| | | (_| | | | | (_|  __/
    |_|\___/   \___|_| |_|\___|_|  \__, |\__, ||_.__/ \__,_|_|\__,_|_| |_|\___\___|
                                   |___/ |___/
    10. Energy Balance Verification Plot:
    */

    %utlfkil(d:/png/energybalance.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="energybalance.png";

    /* Energy conservation check */
    proc sgplot data=workx.RADIOSS_DATA;
        title "Energy Balance Verification";
        title2 "(Internal + Kinetic) / External Work";

        band x=time upper=1.015 lower=0.985 /
             fillattrs=(color=lightgreen transparency=0.7)
             legendlabel="±5% Tolerance";

        series x=time y=ENERGY_BALANCE /
               lineattrs=(color=black thickness=2);

        refline 1 / axis=y label="Perfect Conservation"
                    lineattrs=(color=red pattern=dash thickness=1.5);

        xaxis label="Time" grid;
        yaxis label="Energy Balance Ratio"
              values=(0.985 to 1.015 by 0.005)
              grid;
    run;

    ods graphics off;
    ods _all_ close;
    ods listing;

    /* _         _           _   _                           _
    / / |  _ __ | | __ _ ___| |_(_) ___  __      _____  _ __| | __
    | | | | `_ \| |/ _` / __| __| |/ __| \ \ /\ / / _ \| `__| |/ /
    | | | | |_) | | (_| \__ \ |_| | (__   \ V  V / (_) | |  |   <
    |_|_| | .__/|_|\__,_|___/\__|_|\___|   \_/\_/ \___/|_|  |_|\_\
          |_|

    11. Plastic Work Development Plot:
    */


    %utlfkil(d:/png/plasticwork.png);

    ods html(id=add_dest) gpath="d:\png";
    ods graphics on /reset=all imagename="plasticwork.png";


    /* Plastic work fraction */
    proc sgplot data=workx.RADIOSS_DATA(where=(INTERNAL_ENERGY > 0));
        title "Plastic Work Development";
        title2 "Fraction of Internal Energy from Plastic Deformation";

        series x=time y=PLASTIC_FRACTION /
               lineattrs=(color=brown thickness=2)
               markers
               markerattrs=(color=brown symbol=diamondfilled size=6) ;


        refline 0.997 / axis=y label="Final Ratio (0.997)"
                        lineattrs=(color=green pattern=dash);

        xaxis label="Time" grid;
        yaxis label="Plastic Work / Internal Energy"
              values=(0 to 1 by 0.1)
              grid;

        inset "Final State: 99.7% Plastic" /
              position=bottomright border textattrs=(size=10);
    run;

    ods graphics off;
    ods _all_ close;
    ods listing;


    /* ____        _        _
    / |___ \   ___| |_ __ _| |_   ___ _   _ _ __ ___  _ __ ___   __ _ _ __ _   _
    | | __) | / __| __/ _` | __| / __| | | | `_ ` _ \| `_ ` _ \ / _` | `__| | | |
    | |/ __/  \__ \ || (_| | |_  \__ \ |_| | | | | | | | | | | | (_| | |  | |_| |
    |_|_____| |___/\__\__,_|\__| |___/\__,_|_| |_| |_|_| |_| |_|\__,_|_|   \__, |
                                                                           |___/
    12. Statistical Summary Report:
    */

    /* Generate summary statistics */
    proc means data=workx.RADIOSS_DATA n mean std min max;
        var INTERNAL_ENERGY KINETIC_ENERGY X_MOMENTUM TIME_STEP
            ENERGY_BALANCE PLASTIC_FRACTION;
        title "OpenRadioss Simulation Statistical Summary";
    run;

    /* Create output dataset of final state */
    data FINAL_STATE;
        set workx.RADIOSS_DATA end=last;
        if last;

        format ENERGY_BALANCE PLASTIC_FRACTION percent8.2;

        keep time INTERNAL_ENERGY KINETIC_ENERGY X_MOMENTUM
             TIME_STEP EXTERNAL_WORK PLASTIC_WORK
             ENERGY_BALANCE PLASTIC_FRACTION;
    run;

    proc print data=FINAL_STATE;
        title "Final Simulation State (t=40.0)";
        format INTERNAL_ENERGY KINETIC_ENERGY EXTERNAL_WORK
               PLASTIC_WORK 8.2;
    run;


    /*---

    OpenRadioss Simulation Statistical Summary

    The MEANS Procedure

    Variable            Label                       N            Mean         Std Dev         Minimum         Maximum
    -----------------------------------------------------------------------------------------------------------------
    INTERNAL_ENERGY                              4000     365.0552198     210.2523175               0     665.0000000
    KINETIC_ENERGY                               4000       0.0164698       0.0013097               0       0.0265000
    X_MOMENTUM                                   4000       0.0353944       0.0011854               0       0.0529000
    TIME_STEP                                    4000     0.000267131     0.000028463     0.000196000     0.000284000
    ENERGY_BALANCE      Energy Balance Ratio     3999       0.9999965     0.000609135       0.9915069       1.0059211
    PLASTIC_FRACTION    Plastic Work Fraction    3999       0.9596145       0.1013003               0       0.9969925
    -----------------------------------------------------------------------------------------------------------------


    Final Simulation State (t=40.0)

                   INTERNAL_    KINETIC_                   TIME_     EXTERNAL_    PLASTIC_     ENERGY_    PLASTIC_
    Obs    TIME     ENERGY       ENERGY     X_MOMENTUM      STEP       WORK         WORK       BALANCE    FRACTION

     1      40       665.00         0.02      0.0353      .000196      665.00       663.00     100.0%      99.70%

    ---**/

    /* _____                                                   _   _                              ____           _ _
    / |___ /   _ __  _ __ ___   __ _ _ __ __ _ _ __ ___   __ _| |_(_) ___   ___  _ __   ___ _ __ |  _ \ __ _  __| (_) ___  ___ ___
    | | |_ \  | `_ \| `__/ _ \ / _` | `__/ _` | `_ ` _ \ / _` | __| |/ __| / _ \| `_ \ / _ \ `_ \| |_) / _` |/ _` | |/ _ \/ __/ __|
    | |___) | | |_) | | | (_) | (_| | | | (_| | | | | | | (_| | |_| | (__ | (_) | |_) |  __/ | | |  _ < (_| | (_| | | (_) \__ \__ \
    |_|____/  | .__/|_|  \___/ \__, |_|  \__,_|_| |_| |_|\__,_|\__|_|\___| \___/| .__/ \___|_| |_|_| \_\__,_|\__,_|_|\___/|___/___/
              |_|       _      |___/                                            |_|
    __      _____  _ __| | _____
    \ \ /\ / / _ \| `__| |/ / __|
     \ V  V / (_) | |  |   <\__ \
      \_/\_/ \___/|_|  |_|\_\___/

    */

    see the rad files in this repo

    %utlfkil(d:/openradioss/exec/Bumper_Beam_AP_meshed.h3d  );
    %utlfkil(d:/openradioss/exec/Bumper_Beam_AP_meshedT01           );
    %utlfkil(d:/openradioss/exec/Bumper_Beam_AP_meshed_0000.out     );
    %utlfkil(d:/openradioss/exec/Bumper_Beam_AP_meshed_0000_0001.rst);
    %utlfkil(d:/openradioss/exec/Bumper_Beam_AP_meshed_0001.out     );

    options set=PYTHONHOME "D:\py314";
    proc python;
    submit;
    import time
    import os
    import subprocess
    import sys

    os.chdir(r"D:\OpenRadioss")
    openradioss_path = r"D:\OpenRadioss"
    exec_dir = os.path.join(openradioss_path, "exec")
    model_dir = os.path.join(openradioss_path, "model_dir")

    input_file_0000 = os.path.join(model_dir, "Bumper_Beam_AP_meshed_0000.rad")
    input_file_0001 = os.path.join(model_dir, "Bumper_Beam_AP_meshed_0001.rad")
    starter_exe = "starter_win64.exe"
    engine_exe = "engine_win64.exe"

    # === CRITICAL: Set ALL environment variables ===
    os.environ["OPENRADIOSS_PATH"] = openradioss_path
    os.environ["RAD_CFG_PATH"] = os.path.join(openradioss_path, "hm_cfg_files")
    os.environ["RAD_H3D_PATH"] = os.path.join(openradioss_path, "extlib", "h3d", "lib", "win64")
    os.environ["KMP_STACKSIZE"] = "400m"
    os.environ["PATH"] = (
        f"{exec_dir};"
        f"{os.path.join(openradioss_path, 'extlib', 'hm_reader', 'win64')};"
        f"{os.path.join(openradioss_path, 'extlib', 'intelOneAPI_runtime', 'win64')};"
        f"{os.environ['PATH']}"
    )

    def modify_for_single_cycle(input_file_path):
        """Modify the .rad file to run only one cycle instead of 100"""
        try:
            with open(input_file_path, 'r') as f:
                content = f.read()

            # Split into lines
            lines = content.split('\n')
            modified = False

            # Find /RUN line and modify the next line (cycle count)
            for i, line in enumerate(lines):
                if '/RUN' in line and i+1 < len(lines):
                    # Next line should be the cycle count
                    # Remove any whitespace and check if it's a number
                    cycle_line = lines[i+1].strip()
                    if cycle_line.isdigit():
                        old_cycles = int(cycle_line)
                        lines[i+1] = '                 1'  # Set to 1 cycle
                        print(f"Changed cycle count from {old_cycles} to 1")
                        modified = True

            if not modified:
                print("WARNING: Could not find /RUN line with cycle count")
                # Try adding termination time as fallback
                lines.append('/TERMINATION')
                lines.append('                 1.0000000E-6')
                print("Added termination time instead")

            # Write back to file
            with open(input_file_path, 'w') as f:
                f.write('\n'.join(lines))

            print(f"Successfully modified {input_file_path} for single cycle run")
            return True

        except Exception as e:
            print(f"Error modifying input file: {e}")
            return False

    def run_starter():
        # First modify for single cycle
        if not modify_for_single_cycle(input_file_0000):
            print("Failed to modify input file for single cycle")
            return False

        cmd = [os.path.join(exec_dir, starter_exe), "-i", input_file_0000, "-nt", "4"]
        print(f"Running: {' '.join(cmd)}")
        print(f"Working dir: {exec_dir}")
        print(f"Input exists: {os.path.exists(input_file_0000)}")

        result = subprocess.run(cmd, cwd=exec_dir, text=True)
        print(f"Return code: {result.returncode}")

        # Check if files generated
        print(f"Generated 0001.rad exists: {os.path.exists(input_file_0001)}")
        return result.returncode == 0

    def run_engine():
        # Also modify the generated 0001 file (in case starter didn't propagate changes)
        modify_for_single_cycle(input_file_0001)

        cmd = [os.path.join(exec_dir, engine_exe), "-i", input_file_0001, "-nt", "4"]
        print(f"Running: {' '.join(cmd)}")
        print(f"Input exists: {os.path.exists(input_file_0001)}")

        start_time = time.perf_counter()

        try:
            # Run with timeout to prevent hanging
            result = subprocess.run(
                cmd,
                cwd=exec_dir,
                text=True,
                timeout=60,  # 60 second timeout for single cycle
                creationflags=subprocess.CREATE_NO_WINDOW if sys.platform == "win32" else 0
            )

            end_time = time.perf_counter()
            duration_seconds = end_time - start_time

            print(f"Execution completed in {duration_seconds:.2f} seconds")
            print(f"Return code: {result.returncode}")

            return result.returncode == 0

        except subprocess.TimeoutExpired:
            print("Engine timed out after 60 seconds (shouldn't happen for single cycle)")
            return False

    if __name__ == "__main__":
        if run_starter() and run_engine():
            print("Single cycle simulation completed successfully.")
            sys.exit(1)
        else:
            print("Simulation failed.")
            sys.exit(1)
    endsubmit;
    run;quit;


    /*---
    Altair SLC

    The PYTHON Procedure

    WARNING: Could not find /RUN line with cycle count

    Added termination time instead

    Successfully modified D:\OpenRadioss\model_dir\Bumper_Beam_AP_meshed_0000.rad for single cycle run

    Running: D:\OpenRadioss\exec\starter_win64.exe -i D:\OpenRadioss\model_dir\Bumper_Beam_AP_meshed_0000.rad -nt 4

    Working dir: D:\OpenRadioss\exec

    Input exists: True

    Return code: 0

    Generated 0001.rad exists: True

    Changed cycle count from 100 to 1

    Successfully modified D:\OpenRadioss\model_dir\Bumper_Beam_AP_meshed_0001.rad for single cycle run

    Running: D:\OpenRadioss\exec\engine_win64.exe -i D:\OpenRadioss\model_dir\Bumper_Beam_AP_meshed_0001.rad -nt 4

    Input exists: True

    Execution completed in 44.30 seconds

    Return code: 0

    Single cycle simulation completed successfully.

    ---*/


    /*              _
      ___ _ __   __| |
     / _ \ `_ \ / _` |
    |  __/ | | | (_| |
     \___|_| |_|\__,_|

    */
