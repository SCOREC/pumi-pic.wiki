## GITR Fields (profile) structure
<pre>
dimensions:
        n_x = 200 ;
        n_z = 200 ;
        n_r_sheathDTS = 400 ;
        n_z_sheathDTS = 400 ;
        n_r_closestGeom = 300 ;
        n_z_closestGeom = 400 ;
        NclosestGeom = 6 ;
        n_r_closestGeom_sheath = 300 ;
        n_z_closestGeom_sheath = 400 ;
        NclosestGeom_sheath = 6 ;
variables:
        double gridx(n_x) ;
        double gridz(n_z) ;
        double gridRsheathDTS(n_r_sheathDTS) ;
        double gridZsheathDTS(n_z_sheathDTS) ;
        double gridRcloseGeom(n_r_closestGeom) ;
        double gridZcloseGeom(n_z_closestGeom) ;
        double gridRcloseGeom_sheath(n_r_closestGeom_sheath) ;
        double gridZcloseGeom_sheath(n_z_closestGeom_sheath) ;
        double ne(n_z, n_x) ;
        double ni(n_z, n_x) ;
        double te(n_z, n_x) ;
        double ti(n_z, n_x) ;
        double gradTe1(n_z, n_x) ;
        double gradTe2(n_z, n_x) ;
        double gradTi1(n_z, n_x) ;
        double gradTi2(n_z, n_x) ;
        double flowVr(n_z, n_x) ;
        double flowVz(n_z, n_x) ;
        double flowVt(n_z, n_x) ;
        double Efieldr(n_z, n_x) ;
        double Efieldz(n_z, n_x) ;
        double LConn(n_z, n_x) ;
        double sheathDTS(n_z_sheathDTS, n_r_sheathDTS) ;
        int closeGeomIndex(n_z_closestGeom, n_r_closestGeom, NclosestGeom) ;
        int closeGeomIndex_sheath(n_z_closestGeom_sheath, n_r_closestGeom_sheath, NclosestGeom_sheath) ;
data:

 gridx = 1, 1.00753768844221, 1.01507537688442, 1.02261306532663, 
--
    2.47738693467337, 2.48492462311558, 2.49246231155779, 2.5 ;

 gridz = -1.4, -1.38693467336683, -1.37386934673367, -1.3608040201005, 
--
    1.18693467336683, 1.2 ;

 gridRsheathDTS = 1, 1.00350877192982, 1.00701754385965, 1.01052631578947, 
--
    2.38947368421053, 2.39298245614035, 2.39649122807018, 2.4 ;

 gridZsheathDTS = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 gridRcloseGeom = 1, 1.00468227424749, 1.00936454849498, 1.01404682274247, 
--
    2.38595317725752, 2.39063545150502, 2.39531772575251, 2.4 ;

 gridZcloseGeom = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 gridRcloseGeom_sheath = 1, 1.00468227424749, 1.00936454849498, 
--
    2.4 ;

 gridZcloseGeom_sheath = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 ne =
  1.98649903378769e+19, 2.1119603462018e+19, 2.24189085288896e+19, 
--
    1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17 ;

 ni =
  1.9661668880593e+19, 2.09034408321793e+19, 2.21894472970803e+19, 
--
    1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17 ;

 te =
  3, 3, .., 340.927176252672,.., 405.829306983027,.., 541.8270,.. 
--
   7.88565725220225, .., 3.6635221374643,.., 3, 3 ;

 ti = same as te above

 gradTe1 =
  0, 0, .., 6.38661510953612e-18,.., 1.17049277572215e-15,.., .. -6.91003488971679e-17,.., 0, 0 ;

 gradTe2 = same as above
 gradTi1 = same as above 
 gradTi2 = same as above 

 flowVr =
  0,.., -108.432907104492,.., 40.9410667419434,.., 643.892211914062,.., -5144.53564453125,..
--
    -733.353942871094, .., -0.., NaN ;

 flowVz = same as above
 flowVt = same as above but peak to +/- 25000 or so

 Efieldr = same as above peaks to +/- 8000
 Efieldz = same as above

 LConn =
  0.399622589349747, 0.402646750211716,.., 1.10811240572278, 1.10491635770576,.., 
--
    3.23120355606079, 3.23131155967712,.., 0, 0 ;

 sheathDTS =
  0.132228962881514, .., 0.101338402131447,..,0.004276,..,
--
    0.20488891419676, 0.205679356764163 ;

 closeGeomIndex =
  20, 19, 21, 22, 23, 24,..,7, 6, 5, 4, 14, 15,..,
--
  0, 1, 34, 33, 32, 31 ;

 closeGeomIndex_sheath =
  20, 19, 21, 18, 17, 11,
--
  0, 1, 2, 3, 4, 5 ;
}

</pre>

***

## ADAS Data Structure

<pre>
ADAS_Rates_W_structure for Tungsten W(z=74)

dimensions:
	scalar = 1 ;
	pair = 2 ;
	n_Temperatures_Ionize = 24 ;
	n_Densities_Ionize = 24 ;
	n_Temperatures_Recombine = 35 ;
	n_Densities_Recombine = 5 ;
	n_ChargeStates_Ionize = 74 ;
	n_ChargeStates_Recombine = 74 ;
variables:
	int Atomic_Number(scalar) ;
	double gridTemperature_Ionization(n_Temperatures_Ionize) ;
	double gridDensity_Ionization(n_Densities_Ionize) ;
	double gridTemperature_Recombination(n_Temperatures_Recombine) ;
	double gridDensity_Recombination(n_Densities_Recombine) ;
	double gridChargeState_Ionization(pair, n_ChargeStates_Ionize) ;
	double gridChargeState_Recombination(pair, n_ChargeStates_Recombine) ;
	double IonizationRateCoeff(n_ChargeStates_Ionize, n_Temperatures_Ionize, n_Densities_Ionize) ;
	double RecombinationRateCoeff(n_ChargeStates_Recombine, n_Temperatures_Recombine, n_Densities_Recombine) ;
data:

 Atomic_Number = 74 ;

 gridTemperature_Ionization = 0, 0.2043, 0.40861, 0.61291, 0.81721, 1.02152, 
    1.22582, 1.43012, 1.63442, 1.83873, 2.04303, 2.24733, 2.45164, 2.65594, 
--
    4.49467, 4.69897 ;

 gridDensity_Ionization = 14, 14.30435, 14.6087, 14.91304, 15.21739, 
    15.52174, 15.82609, 16.13043, 16.43478, 16.73913, 17.04348, 17.34783, 
--
    19.78261, 20.08696, 20.3913, 20.69565, 21 ;

 gridTemperature_Recombination = 0, 0.13535, 0.27071, 0.40606, 0.54142, 
    0.67677, 0.81213, 0.94748, 1.08284, 1.21819, 1.35355, 1.4889, 1.62426, 
--
    3.92529, 4.06064, 4.196, 4.33135, 4.46671, 4.60206 ;

 gridDensity_Recombination = 17, 18, 19, 20, 21 ;

 gridChargeState_Ionization =
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 
--
    58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74 ;

 gridChargeState_Recombination =
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 
--
    58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74 ;

 IonizationRateCoeff =
  -16.22985, -16.22985, -16.22985, -16.22985, -16.22985, -16.22985, 
--
    -20.02328, -20.02328, -20.02328, -20.02328, -20.02328, -20.02328 ;

 RecombinationRateCoeff =
  -17.66843, -17.68984, -17.70588, -17.71774, -17.72646,
--
  -17.19795, -17.19795, -17.19795, -17.19795, -17.19795 ;
}
</pre>


***

## GITR BField structure

Magnetic Field is read from file (eg. ar2Input.nc) given in section Bfield of gitrInput.cfg.
There are 3 values at each 2D/3D grid point, br, bt, bz [grids](https://github.com/ORNL-Fusion/GITR/blob/master/src/gitr.cpp#L243).

<pre>
dimensions:
	nR = 200 ;
	nZ = 200 ;
	nSpec = 5 ;
	nlim = 89 ;
	nLCFS = 93 ;
	scalar = 1 ;
variables:
	float AtomicZ(nSpec) ;
	float amu(nSpec) ;
	float rMin(scalar) ;
	float rMax(scalar) ;
	float zMin(scalar) ;
	float zMax(scalar) ;
	float r(nR) ;
	float z(nZ) ;
	float br(nZ, nR) ;
	float bt(nZ, nR) ;
	float bz(nZ, nR) ;
	float Density_m3(nSpec, nZ, nR) ;
	float Temp_eV(nSpec, nZ, nR) ;
	float nuOmg(nSpec, nZ, nR) ;
	float jAnt(nZ, nR) ;
	float jAnt_r(nZ, nR) ;
	float jAnt_z(nZ, nR) ;
	float jAnt_t(nZ, nR) ;
	short LimMask(nZ, nR) ;
	float Lim_r(nlim) ;
	float Lim_z(nlim) ;
	float LCFS_r(nLCFS) ;
	float LCFS_z(nLCFS) ;
	float kPerSq_F(nZ, nR) ;
	float kPerSq_S(nZ, nR) ;
data:

 AtomicZ = -0.9986416, 0.9986416, 0.9986416, 0.9986416, 0.9986416 ;

 amu = 0.000544654, 1.996865, 0.9984327, 1.996865, 12.01706 ;

 rMin = 0.8 ;

 rMax = 2.45 ;

 zMin = -1.5 ;

 zMax = 1.4 ;

 r = 0.8, 0.8082915, 0.8165829, 0.8248744, 0.8331658, 0.8414573, 0.8497487, 
--
    2.400251, 2.408543, 2.416834, 2.425126, 2.433417, 2.441709, 2.45 ;

 z = -1.5, -1.485427, -1.470854, -1.456281, -1.441709, -1.427136, -1.412563, 
--
    1.356282, 1.370854, 1.385427, 1.4 ;

 br =
  0.08730167, 0.08730167, 0.08730167, 0.08730167, 0.08730167, 0.08735268, 
--
    0.1436632, 0.1426306, 0.1412455, 0.1397283 ;

 bt =
  -3.042575, -3.042575, -3.042575, -3.042575, -3.042575, -3.037378, 
--
    -1.061127, -1.05749, -1.053875, -1.050278, -1.046718, -1.043174 ;

 bz =
  -0.4086775, -0.4086775, -0.4086775, -0.4086775, -0.4086775, -0.4106067, 
--
    0.03149703 ;

 Density_m3 =
  9.07338e+16, 9.07338e+16, 9.07338e+16, 9.07338e+16, 9.07338e+16, 
--
    5e+14, 5e+14, 5e+14, 5e+14, 5e+14, 5e+14, 5e+14, 5e+14 ;

 Temp_eV =
  0.6494304, 0.6494304, 0.6494304, 0.6494304, 0.6494304, 0.7259904, 1.368981, 
--
    0.001, 0.001 ;

 nuOmg =
  10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 10, 
--
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;

 jAnt =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 jAnt_r =
  -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, 
--
    -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0 ;

 jAnt_z =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 jAnt_t =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 LimMask =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 Lim_r = 1.016, 1.016, 1.018, 1.018, 1.018, 1.018, 1.018, 1.018, 1.018, 
    1.018, 1.016, 1.012, 1.001, 1.029, 1.042, 1.046, 1.056, 1.097, 1.108, 
--
    1.555, 1.412, 1.273, 1.153, 1.016, 1.016, 1.016, 1.016, 1.016 ;

 Lim_z = 0, 0.964, 0.968, 1.001, 1.019, 1.077, 1.07, 1.096, 1.113, 1.138, 
    1.147, 1.165, 1.217, 1.217, 1.1624, 1.16238, 1.1626, 1.1645, 1.16594, 
--
    -1.366, -1.366, -1.366, -1.366, -1.366, -1.229, -0.8, -0.415, -0.4, 0 ;

 LCFS_r = 1.03437, 1.036203, 1.040755, 1.050458, 1.0598, 1.070041, 1.080051, 
    1.091905, 1.099587, 1.106704, 1.116391, 1.124085, 1.132562, 1.145469, 
--
    1.036714, 1.03437 ;

 LCFS_z = -0.05, 0.05, 0.125, 0.225, 0.3, 0.375, 0.45, 0.55, 0.625, 0.7, 0.8, 
    0.875, 0.95, 1.040179, 1.107015, 1.098283, 1.085812, 1.074251, 1.057592, 
--
    -0.45, -0.375, -0.2916136, -0.2, -0.125, -0.05 ;

 kPerSq_F =
  -7218.083, -7057.314, -6901.419, -6750.2, -6603.475, -6461.102, -6323.086, 
--
    -192.4132, -186.6411, -180.9273 ;

 kPerSq_S =
  27907.91, 27286.33, 26683.59, 26098.92, 25531.64, 28614.49, 57888.57, 
--
    -187.5692, -182.255, -176.9952, -171.7891, -166.6362, -161.5352 ;
}

</pre>

Another
<pre>
dimensions:
	nR = 220 ;
	nZ = 260 ;
variables:
	double br(nZ, nR) ;
	double bt(nZ, nR) ;
	double bz(nZ, nR) ;
	double r(nR) ;
	double z(nZ) ;

// global attributes:
		:_NCProperties = "version=1|netcdflibversion=4.4.1.1|hdf5libversion=1.8.19" ;
data:

 br =
  0.0257636164347232, 0.0445302236195969, 0.0611299116745109, 
--
    -0.1026928803495 ;

 bt =
  3.39613686857157, 3.37308535036271, 3.35032803028346, 3.32785680695089, 
--
    1.36932766642418, 1.36555541391165, 1.36180388585126, 1.35807291425347 ;

 bz =
  0.127004877914957, 0.0861293824661603, 0.0458020706429397, 
--
    -0.00736017808455464 ;

 r = 1, 1.00684931506849, 1.01369863013699, 1.02054794520548, 
    1.02739726027397, 1.03424657534247, 1.04109589041096, 1.04794520547945, 
--
    2.47945205479452, 2.48630136986301, 2.49315068493151, 2.5 ;

 z = -1.5, -1.48841698841699, -1.47683397683398, -1.46525096525097, 
    -1.45366795366795, -1.44208494208494, -1.43050193050193, 
--
    1.5 ;
}
</pre>

***

## GITR Fields (profile) structure

<pre>
dimensions:
        n_x = 200 ;
        n_z = 200 ;
        n_r_sheathDTS = 400 ;
        n_z_sheathDTS = 400 ;
        n_r_closestGeom = 300 ;
        n_z_closestGeom = 400 ;
        NclosestGeom = 6 ;
        n_r_closestGeom_sheath = 300 ;
        n_z_closestGeom_sheath = 400 ;
        NclosestGeom_sheath = 6 ;
variables:
        double gridx(n_x) ;
        double gridz(n_z) ;
        double gridRsheathDTS(n_r_sheathDTS) ;
        double gridZsheathDTS(n_z_sheathDTS) ;
        double gridRcloseGeom(n_r_closestGeom) ;
        double gridZcloseGeom(n_z_closestGeom) ;
        double gridRcloseGeom_sheath(n_r_closestGeom_sheath) ;
        double gridZcloseGeom_sheath(n_z_closestGeom_sheath) ;
        double ne(n_z, n_x) ;
        double ni(n_z, n_x) ;
        double te(n_z, n_x) ;
        double ti(n_z, n_x) ;
        double gradTe1(n_z, n_x) ;
        double gradTe2(n_z, n_x) ;
        double gradTi1(n_z, n_x) ;
        double gradTi2(n_z, n_x) ;
        double flowVr(n_z, n_x) ;
        double flowVz(n_z, n_x) ;
        double flowVt(n_z, n_x) ;
        double Efieldr(n_z, n_x) ;
        double Efieldz(n_z, n_x) ;
        double LConn(n_z, n_x) ;
        double sheathDTS(n_z_sheathDTS, n_r_sheathDTS) ;
        int closeGeomIndex(n_z_closestGeom, n_r_closestGeom, NclosestGeom) ;
        int closeGeomIndex_sheath(n_z_closestGeom_sheath, n_r_closestGeom_sheath, NclosestGeom_sheath) ;
data:

 gridx = 1, 1.00753768844221, 1.01507537688442, 1.02261306532663, 
--
    2.47738693467337, 2.48492462311558, 2.49246231155779, 2.5 ;

 gridz = -1.4, -1.38693467336683, -1.37386934673367, -1.3608040201005, 
--
    1.18693467336683, 1.2 ;

 gridRsheathDTS = 1, 1.00350877192982, 1.00701754385965, 1.01052631578947, 
--
    2.38947368421053, 2.39298245614035, 2.39649122807018, 2.4 ;

 gridZsheathDTS = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 gridRcloseGeom = 1, 1.00468227424749, 1.00936454849498, 1.01404682274247, 
--
    2.38595317725752, 2.39063545150502, 2.39531772575251, 2.4 ;

 gridZcloseGeom = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 gridRcloseGeom_sheath = 1, 1.00468227424749, 1.00936454849498, 
--
    2.4 ;

 gridZcloseGeom_sheath = -1.4, -1.39498746867168, -1.38997493734336, 
--
    0.589974937343358, 0.594987468671679, 0.6 ;

 ne =
  1.98649903378769e+19, 2.1119603462018e+19, 2.24189085288896e+19, 
--
    1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17 ;

 ni =
  1.9661668880593e+19, 2.09034408321793e+19, 2.21894472970803e+19, 
--
    1e+17, 1e+17, 1e+17, 1e+17, 1e+17, 1e+17 ;

 te =
  3, 3, .., 340.927176252672,.., 405.829306983027,.., 541.8270,.. 
--
   7.88565725220225, .., 3.6635221374643,.., 3, 3 ;

 ti = same as te above

 gradTe1 =
  0, 0, .., 6.38661510953612e-18,.., 1.17049277572215e-15,.., .. -6.91003488971679e-17,.., 0, 0 ;

 gradTe2 = same as above
 gradTi1 = same as above 
 gradTi2 = same as above 

 flowVr =
  0,.., -108.432907104492,.., 40.9410667419434,.., 643.892211914062,.., -5144.53564453125,..
--
    -733.353942871094, .., -0.., NaN ;

 flowVz = same as above
 flowVt = same as above but peak to +/- 25000 or so

 Efieldr = same as above peaks to +/- 8000
 Efieldz = same as above

 LConn =
  0.399622589349747, 0.402646750211716,.., 1.10811240572278, 1.10491635770576,.., 
--
    3.23120355606079, 3.23131155967712,.., 0, 0 ;

 sheathDTS =
  0.132228962881514, .., 0.101338402131447,..,0.004276,..,
--
    0.20488891419676, 0.205679356764163 ;

 closeGeomIndex =
  20, 19, 21, 22, 23, 24,..,7, 6, 5, 4, 14, 15,..,
--
  0, 1, 34, 33, 32, 31 ;

 closeGeomIndex_sheath =
  20, 19, 21, 18, 17, 11,
--
  0, 1, 2, 3, 4, 5 ;
}

</pre>

***

## GITR ftridyn structure

<pre>
dimensions:
	nE = 50 ;
	nA = 10 ;
	nEdistBins = 100 ;
	nAdistBins = 50 ;
variables:
	double spyld(nE, nA) ;
	double rfyld(nE, nA) ;
	double E(nE) ;
	double A(nA) ;
	double cosXDist(nE, nA, nAdistBins) ;
	double cosYDist(nE, nA, nAdistBins) ;
	double cosZDist(nE, nA, nAdistBins) ;
	double cosXDistRef(nE, nA, nAdistBins) ;
	double cosYDistRef(nE, nA, nAdistBins) ;
	double cosZDistRef(nE, nA, nAdistBins) ;
	double energyDist(nE, nA, nEdistBins) ;
	double energyDistRef(nE, nA, nEdistBins) ;
	double eDistEgrid(nEdistBins) ;
	double cosDistAgrid(nAdistBins) ;

// global attributes:
		:_NCProperties = "version=1|netcdflibversion=4.4.1.1|hdf5libversion=1.10.1" ;
data:

 spyld =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
--
  0.6448, 0.6818, 0.8277, 1.1047, 1.424, 1.7058, 1.8391, 1.6472, 0.814, 0.1371 ;

 rfyld =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
--
    0.9959 ;

 E = 1, 1.15139539932645, 1.32571136559011, 1.52641796717523, 
    1.75751062485479, 2.02358964772516, 2.32995181051537, 2.68269579527973, 
--
    868.511373751352, 1000 ;

 A = 0, 10, 20, 30, 40, 50, 60, 70, 80, 89.9 ;

 cosXDist =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    45, 41, 30, 24, 30, 20, 18, 10, 15, 11, 2 ;

 cosYDist =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    27, 25, 33, 34, 29, 32, 24, 27, 25, 23, 26 ;

 cosZDist =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    17, 24, 19, 14, 17, 24, 15, 25, 22 ;

 cosXDistRef =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    426, 522, 649, 774, 966, 999, 1116, 1184, 864, 331 ;

 cosYDistRef =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    12, 11, 10, 9, 7, 9, 6, 7, 8, 1, 2, 0, 0, 1, 3, 1, 1, 0 ;

 cosZDistRef =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    229, 307, 389, 577, 804, 876, 1007 ;

 energyDist =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    1, 5, 0, 3, 1, 2, 2, 1, 4, 1, 1, 2, 4, 1 ;

 energyDistRef =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0 ;

 eDistEgrid = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 
    18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 
--
    90, 91, 92, 93, 94, 95, 96, 97, 98, 99 ;

 cosDistAgrid = 0, 1.8, 3.6, 5.4, 7.2, 9, 10.8, 12.6, 14.4, 16.2, 18, 19.8, 
    21.6, 23.4, 25.2, 27, 28.8, 30.6, 32.4, 34.2, 36, 37.8, 39.6, 41.4, 43.2, 
--
    68.4, 70.2, 72, 73.8, 75.6, 77.4, 79.2, 81, 82.8, 84.6, 86.4, 88.2 ;
}

</pre>

***

## Geometry Structure

In [gitrInput.cfg](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3Dgeom/input/gitrInput.cfg) file, the geometry part specifies the filename to search for.
<pre>
geometry = 
{
    fileString = "gitrGeometry.cfg";
}
</pre>

The [geometry file](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3Dgeom/input/gitrGeometry.cfg) contains:
<pre>
geom = 
{ 
   x1 = [1.0,1.0,1.0,1.0,2.0,2.0,1.0,1.0,1.0,1.0,1.0,1.0 ] 
   y1 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1,-1.0e-1 ] 
   z1 = [0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,1.0,1.0,0.0,0.0 ] 
   x2 = [2.0,1.0,2.0,1.0,2.0,2.0,1.0,1.0,2.0,1.0,2.0,1.0 ] 
   y2 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,1.0e-1,-1.0e-1,1.0e-1,-1.0e-1,-1.0e-1,1.0e-1,-1.0e-1,1.0e-1 ] 
   z2 = [0.0,1.0,0.0,1.0,0.0,1.0,0.0,0.0,1.0,1.0,0.0,0.0 ] 
   x3 = [2.0,2.0,2.0,2.0,2.0,2.0,1.0,1.0,2.0,2.0,2.0,2.0 ] 
   y3 = [-1.0e-1,-1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1,1.0e-1 ] 
   z3 = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,0.0 ] 
   a = [0.0,0.0,0.0,0.0,2.0e-1,-2.0e-1,2.0e-1,0.0,0.0,0.0,0.0,0.0 ] 
   b = [-1.0,1.0,-1.0,1.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0 ] 
   c = [0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,2.0e-1,-2.0e-1,2.0e-1,-2.0e-1 ] 
   d = [-1.0e-1,1.0e-1,1.0e-1,-1.0e-1,-4.0e-1,4.0e-1,-2.0e-1,-0.0,-2.0e-1,2.0e-1,-0.0,-0.0 ] 
   plane_norm = [1.0,1.0,1.0,1.0,2.0e-1,2.0e-1,2.0e-1,0.0,2.0e-1,2.0e-1,2.0e-1,2.0e-1 ] 
   BCxBA = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,1.0,1.0,1.0,1.0 ] 
   CAxCB = [1.0,1.0,1.0,1.0,1.0,1.0,1.0,0.0,1.0,1.0,1.0,1.0 ] 
   area = [5.0e-1,5.0e-1,5.0e-1,5.0e-1,1.0e-1,1.0e-1,1.0e-1,0.0,1.0e-1,1.0e-1,1.0e-1,1.0e-1 ] 
   Z = [23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,23.0,0.0 ]
   surface = [1,1,1,1,1,1,1,1,1,1,1,1,0]
   theta0=0.0;
   theta1=0.0;
   periodic=0;
}

Another example data from /iter/iter_milestone/3d/input/iterRefinedTest.cfg

geom = 
   x1 = [5.266749e+00,5.284369e+00,5.266746e+00, ..
   y1 = [4.997250e-04,5.016330e-04, ..
   z1 = [-4.265698e+00,-4.283324e+00,..
   x2 = [5.274171e+00,5.266746e+00,..
   y2 = [5.002040e-04,3.825860e-02,...
   z2 = [-4.275962e+00,-4.265698e+00, ..
   x3, y3, z3
    a = [-6.797010e-10,-6.655378e-04, ..
    b = [2.510670e-05,-7.050400e-08, .
    c = [6.801800e-10,-6.652735e-04,
    d = [-6.065188e-09,6.673654e-04, 
   plane_norm = [2.510670e-05,9.410257e-04,
   BCxBA = [1.000000e+00,1.000000e+00,
   CAxCB =..
   area = [1.255335e-05,4.705128e-04,   
   Z = [74.000000,74.000000,
   surface = [0,1,1,0,
   periodic = 1;
   theta0 = 0.0;
   theta1 = 0.116355284
</pre>


### Geometry Hash

<pre>
From [config file](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3DgeomVertex/input/gitrInput.cfg)
geometry_hash = 
{
        nHashes = 2;
        hashX0 = [0.75, 0.5];
        hashX1 = [2.25, 2.5];
        hashY0 = [-0.11, -0.11];
        hashY1 = [0.11, 0.11];
        hashZ0 = [0.5, -0.1];
        hashZ1 = [1.2, 0.5];
        nR_closeGeom = [5,12];
        nY_closeGeom = [10,10];
        nZ_closeGeom = [7,14] ;
        n_closeGeomElements = [5,10];
        fileString = "profiles.nc";
        gridNrString = "nX_hash";
        gridNyString = "nY_hash";
        gridNzString = "nZ_hash";
        nearestNelementsString = "nN_hash";
        gridRString = "gridx_hash";
        gridYString = "gridy_hash";
        gridZString = "gridz_hash";
        closeGeomString = "geomHash3d";
}

Another from [this](https://github.com/ORNL-Fusion/GITR/blob/master/examples/operatorTests/straightLine/3DgeomHash/input/gitrInput.cfg)

geometry_hash = 
{
        nHashes = 1;
        hashX0 = 0.8;
        hashX1 = 2.2;
        hashY0 = -1.2;
        hashY1 = 1.2;
        hashZ0 = -0.2;
        hashZ1 = 1.2;
        nR_closeGeom = 20;
        nY_closeGeom = 30;
        nZ_closeGeom = 20;
        n_closeGeomElements = 6;
        fileString = "geomHash0.nc";
        gridNrString = "nR";
        gridNyString = "nY";
        gridNzString = "nZ";
        nearestNelementsString = "n";
        gridRString = "gridR";
        gridYString = "gridY";
        gridZString = "gridZ";
        closeGeomString = "hash";
}

NOTE:  No "nR" found as string name, but there is as value in config w.r.t fieldCfgString+"nR" in importHashNs(..)


The hash file (profiles.nc in the first example) has data:

dimensions:
        nR = 600 ;
        nZ = 900 ;
        n = 10 ;
variables:
        float gridR(nR) ;
        float gridZ(nZ) ;
        int hash(nR, nZ, n) ;

data:

 gridR = 1, 1.002504, 1.005008, 1.007513, 1.010017, 1.012521, 1.015025, 
--
    2.489983, 2.492487, 2.494992, 2.497496, 2.5 ;

 gridZ = -1.5, -1.496663, -1.493326, -1.489989, -1.486652, -1.483315, 
--
    1.483315, 1.486652, 1.489989, 1.493326, 1.496663, 1.5 ;

 hash =
  82, 81, 83, 84, 80, 79, 78, 75, 76, 77,
--
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;
}
</pre>

#### Sheath Geometry

<pre>

dimensions:
        nR = 500 ;
        nY = 1 ;
        nZ = 700 ;
        n_ = 10 ;
variables:
        double gridR(nR) ;
        double gridZ(nZ) ;
        int hash_sheath(nR, nZ, n_) ;

data:

 gridR = 1, 1.00300598144531, 1.00601208209991, 1.00901806354523, 
--
    2.49098205566406, 2.49398803710938, 2.49699401855469, 2.5 ;

 gridZ = -1.5, -1.49613738059998, -1.49227464199066, -1.48841202259064, 
--
    1.19613718986511, 1.20000004768372 ;

 hash_sheath =
  97, 98, 96, 99, 100, 95, 94, 93, 92, 91,
--
  54, 55, 53, 56, 57, 52, 58, 59, 51, 60 ;
}
</pre>

***

## GITR Magnetic Connection  Length, LcS

There are 2D and 3D input. Structures of both are given here

#### 3D

https://github.com/ORNL-Fusion/GITR/blob/master/pisces/piscesLowFlux/updated/input/LcS.nc  (39 MB)
<pre>
dimensions:
        nTracers = 560000 ;
        nR = 80 ;
        nY = 70 ;
        nZ = 100 ;
variables:
        double Lc(nTracers) ;
        double s(nTracers) ;
        double noIntersection(nTracers) ;
        double gridR(nR) ;
        double gridY(nY) ;
        double gridZ(nZ) ;
        double flowVr(nTracers) ;
        double flowVt(nTracers) ;
        double flowVz(nTracers) ;
        double PSEr(nTracers) ;
        double PSEt(nTracers) ;
        double PSEz(nTracers) ;

// global attributes:
                :_NCProperties = "version=1|netcdflibversion=4.4.1.1|hdf5libversion=1.10.1" ;
data:

 Lc = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;

 s = -0.499970614910126, -0.499970614910126, -0.499970614910126, 
    -0.499970614910126, -0.499970614910126, -0.499970614910126, 
--
    -0.499970614910126, -0.499970614910126 ;

 noIntersection = 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 
    1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 
--
    1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 ;

 gridR = -0.0759999975562096, -0.0740759447216988, -0.0721518993377686, 
    -0.0702278465032578, -0.0683037936687469, -0.0663797408342361, 
--
    0.0740759447216988, 0.0759999975562096 ;

 gridY = -0.0759999975562096, -0.0737970992922783, -0.071594201028347, 
    -0.0693913027644157, -0.0671884045004845, -0.0649855062365532, 
--
    0.0759999975562096 ;

 gridZ = -0.0500000007450581, -0.0474747493863106, -0.0449494943022728, 
    -0.0424242429435253, -0.0398989915847778, -0.0373737365007401, 
--
    0.19242425262928, 0.194949492812157, 0.197474747896194, 0.200000002980232 ;

 flowVr = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;

 flowVt = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 flowVz = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, -2778.59814453125, -2796.74365234375, 
--
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;

 PSEr = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 ;

 PSEt = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 PSEz = 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
    0, 0, 0, 0, 0, 0, 0, -75.2060546875, -88.8292999267578, 
--
    0, 0, 0, 0, 0 ;
}

</pre>

***

#### 2D

https://github.com/ORNL-Fusion/GITR/blob/master/d3d2/C/sft_benchmarks/a/input/LcS.nc  (6.9MB)

2D Grid dimensions : 
Grid R: 1 to 2.5; 
Grid Z: -1.5 to 1.5

<pre>
Data File:

dimensions:
        nTracers = 300000 ;
        nR = 500 ;
        nY = 1 ;
        nZ = 600 ;
variables:
        double Lc(nTracers) ;
        double s(nTracers) ;
        double noIntersection(nTracers) ;
        double gridR(nR) ;
        double gridY(nY) ;
        double gridZ(nZ) ;
data:
#### Magnetic connection length values on grid ?
 Lc = 0, 0, .. 5.15776872634888, 5.09258604049683,
      .., 98.4308395385742, 91.6830673217773
--
    12.5954723358154, 12.6072311401367.. 0, 0 ;

 s = -100.002952575684, .. , 4.49425268173218, 4.47728061676025, 
--
    3.45552515983582, .., -100.002952575684 ;

 noIntersection = 1, 1,.., 6.155, 6.253...,-100.00295..,-23.15,
--
    19.9215908050537, 16.8607997894287, .. 1 ;

 gridR = 1, 1.00300598144531, 1.00601208209991, 1.00901806354523, 
--
    2.49098205566406, 2.49398803710938, 2.49699401855469, 2.5 ;

 gridY = 0 ;

 gridZ = -1.5, -1.4949916601181, -1.48998332023621, -1.48497498035431, 
--
    1.49499177932739, 1.5 ;
}
</pre>

***

##  Particle Source

#### pisces/final/highFlux/input/particleSourceTungstenHighFlux1e6.nc

3D, y not same.

<pre>
dimensions:
        nP = 100000 ;
variables:
        double x(nP) ;
        double y(nP) ;
        double z(nP) ;
        double vx(nP) ;
        double vy(nP) ;
        double vz(nP) ;
data:

 x = 0.0158617244593326, -0.000377585007585808, -0.0136568997281369, 
    -0.00828123146402669, 0.0112651478659587, -0.0133136791743766, 
--
    0.00354605548773843 ;

 y = -0.0247318858546673, -0.0154149161934889, 0.00569383567378113, 
    0.00320672008923919, -0.00837137760944528, -0.0110015259462584, 
--
    -0.00662772156998375 ;

 z = 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 
    1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 
--
    1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06, 1e-06 ;

 vx = -1086.82637947072, -12.6888540011367, 1.00675298692368, 
    -417.532687029422, -1114.18123244392, 641.684777851238, 
--
    136.69999280747 ;

 vy = 766.422078541174, -3.98527007765131, -0.277892459425544, 
    864.077285466409, 255.372639652903, 260.480545783154, -640.240551592808, 
--
    -117.733442417929, -846.463580597194 ;

 vz = 294.650938859382, 885.474912234057, 2105.98485651766, 1387.90067696873, 
    1358.98485985537, 2238.61052061093, 2732.47160113991, 2541.79806659575, 
--
    361.844162435776, 2036.55975902724, 1394.36125432898, 2259.52235480058 ;
}
</pre>

#### examples/SFT/caseA/2d/input/particleSource.nc

All y's are 0
<pre>
dimensions:
        nP = 1000000 ;
variables:
        double x(nP) ;
        double y(nP) ;
        double z(nP) ;
        double vx(nP) ;
        double vy(nP) ;
        double vz(nP) ;

</pre>

***

## GITR Surface Model

#### simpleSurfaceModel8ev.nc examples/pointPlane/3d/

<pre>
dimensions:
	nE = 2 ;
	nA = 3 ;
	nEdistBins = 100 ;
	nEdistBinsRef = 100 ;
	nAdistBins = 200 ;
variables:
	float E(nE) ;
	float A(nA) ;
	float spyld(nA, nE) ;
	float rfyld(nA, nE) ;
	float cosXDist(nAdistBins, nA, nE) ;
	float cosYDist(nAdistBins, nA, nE) ;
	float cosXDistRef(nAdistBins, nA, nE) ;
	float cosYDistRef(nAdistBins, nA, nE) ;
	float energyDist(nEdistBins, nA, nE) ;
	float energyDistRef(nEdistBinsRef, nA, nE) ;
	float eDistEgrid(nEdistBins) ;
	float eDistEgridRef(nEdistBinsRef) ;
	float phiGrid(nAdistBins) ;
	float thetaGrid(nAdistBins) ;
data:

 E = 0.001, 10000 ;

 A = 0, 45, 89.99 ;

 spyld =
  0.1, 0.1,
--
  0.1, 0.1 ;

 rfyld =
  0.5, 0.5,
--
  0.5, 0.5 ;

 cosXDist =
  0, 0,
--
  0, 0 ;

 cosYDist =
  0, 0,
--
  0, 0 ;

 cosXDistRef =
  0, 0,
--
  0, 0 ;

 cosYDistRef =
  0, 0,
--
  0, 0 ;

 energyDist =
  0, 0,
--
  0, 1 ;

 energyDistRef =
  0, 0,
--
  0, 1 ;

 eDistEgrid = 0, 0.08080808, 0.1616162, 0.2424242, 0.3232323, 0.4040404, 
    0.4848485, 0.5656565, 0.6464646, 0.7272727, 0.8080808, 0.8888889, 
--
    7.757576, 7.838384, 7.919192, 8 ;

 eDistEgridRef = 0, 0.08080808, 0.1616162, 0.2424242, 0.3232323, 0.4040404, 
    0.4848485, 0.5656565, 0.6464646, 0.7272727, 0.8080808, 0.8888889, 
--
    7.757576, 7.838384, 7.919192, 8 ;

 phiGrid = 0, 0.4522613, 0.9045226, 1.356784, 1.809045, 2.261307, 2.713568, 
    3.165829, 3.61809, 4.070352, 4.522613, 4.974874, 5.427135, 5.879397, 
--
    88.64322, 89.09547, 89.54774, 90 ;

 thetaGrid = 0, 0.9045226, 1.809045, 2.713568, 3.61809, 4.522613, 5.427135, 
    6.331658, 7.236181, 8.140703, 9.045226, 9.949749, 10.85427, 11.75879, 
--
    177.2864, 178.1909, 179.0955, 180 ;
}
</pre>

#### piscesSurfaceModelSimpleEckstein_final_highFlux

<pre>
dimensions:
	nEsputtRefCoeff = 50 ;
	nAsputtRefCoeff = 1 ;
	nEsputtRefDistIn = 1 ;
	nAsputtRefDistIn = 1 ;
	nEsputtRefDist = 200 ;
	nAsputtRefDist = 90 ;
variables:
	double Ecoeff(nEsputtRefCoeff) ;
	double Acoeff(nAsputtRefCoeff) ;
	double EsputtRefDistIn(nEsputtRefDistIn) ;
	double AsputtRefDistIn(nAsputtRefDistIn) ;
	double EsputtRefDist(nEsputtRefDist) ;
	double AsputtRefDist(nAsputtRefDist) ;
	double Y(nAsputtRefCoeff, nEsputtRefCoeff) ;
	double R(nAsputtRefCoeff, nEsputtRefCoeff) ;
	double sputtEdistY(nEsputtRefDist, nAsputtRefDistIn, nEsputtRefDistIn) ;
	double sputtAdistY(nAsputtRefDist, nAsputtRefDistIn, nEsputtRefDistIn) ;
	double sputtEdistR(nEsputtRefDist, nAsputtRefDistIn, nEsputtRefDistIn) ;
	double sputtAdistR(nAsputtRefDist, nAsputtRefDistIn, nEsputtRefDistIn) ;
data:

 Ecoeff = 10, 12.0679264063933, 14.5634847750124, 17.5751062485479, 
    21.2095088792019, 25.5954792269954, 30.8884359647748, 37.2759372031494, 
--
    82864.2772854684, 100000 ;

 Acoeff = 90 ;

 EsputtRefDistIn = 0 ;

 AsputtRefDistIn = 0 ;

 EsputtRefDist = 0, 0.251256281407035, 0.50251256281407, 0.753768844221106, 
    1.00502512562814, 1.25628140703518, 1.50753768844221, 1.75879396984925, 
--
    49.2462311557789, 49.4974874371859, 49.748743718593, 50 ;

 AsputtRefDist = 0, 1.01123595505618, 2.02247191011236, 3.03370786516854, 
    4.04494382022472, 5.0561797752809, 6.06741573033708, 7.07865168539326, 
--
    88.9887640449438, 90 ;

 Y =
  0, 0, 0, 0, 0, 5.75718638544448e-10, 8.52292873898346e-07, 
--
    5.13228853976462, 5.40095840266563, 5.66339216874072, 5.91685433894671 ;

 R =
  1.47757009984977e-27, 9.94405812071974e-23, 8.24091176591603e-19, 
--
    0.0171215438719277, 0.0168258735086752 ;

 sputtEdistY =
  0,
--
  0.000135085305367008 ;

 sputtAdistY =
  1,
--
  0 ;

 sputtEdistR =
  0,
--
  0.000135085305367008 ;

 sputtAdistR =
  1,
--
  0 ;
}
</pre>

*** 

## GITR Data Structures

#### [Particle Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Particles.h)
<pre>
Arrays of: index, Position, previous position, velocity, Z, amu, charge, newVelocity, hitWall, wallHit, 
           transitTime, distTraveled, wallIndex, perpDistanceToSurface, weight, PionizationPrevious, 
           PrecombinationPrevious, firstIonizationZ, firstIonizationT
</pre>

#### [Boundary Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Boundary.h)
    periodic,pointLine,surfaceNumber,surface,xyz's,a,b,c,d,plane_norm,area,slope_dzdx,
    intercept_z,Z,amu, potential,ChildLangmuirDist,hitWall,length,distanceToParticle,
     angle,fd,density, ti,ne,te, debyeLength, larmorRadius, flux,startingParticles,impacts,redeposit;

#### [Surfaces Data Structure](https://github.com/ORNL-Fusion/GITR/blob/master/include/Surfaces.h)
 <pre>
  nSurfaces,nE,nA,E0,E,A0,A,dE,dA;
  Arrays of :sumParticlesStrike,  gridE,gridA,sumWeightStrike,grossDeposition, 
             grossErosion,aveSputtYld, sputtYldCount, energyDistribution;
 </pre>

#### [Geometry](https://github.com/ORNL-Fusion/GITR/blob/master/include/hashGeom.h)
    nHashes, nLines, Boundary* boundary, x,y,z, n_closeGeomElements, closeGeom, nR, nY, nZ;

#### [Sheath Geometry](https://github.com/ORNL-Fusion/GITR/blob/master/include/hashGeomSheath.h) 
    nLines, Boundary* boundary, x,y,z, n_closeGeomElements, closeGeom, nR, nY, nZ;

#### [geometry_check](https://github.com/ORNL-Fusion/GITR/blob/master/include/geometryCheck.h#L22)
    Particles *particlesPointer;
    Boundary  *boundaryVector;
    Surfaces *surfaces;
    nLines, dt, nHashes, n[R,Y,Z]_closeGeom, n_closeGeomElements,closeGeomGrid[r,y,z],closeGeom;
    nEdist, E0dist, Edist,nAdist, A0dist, Adist;

*** 
 
