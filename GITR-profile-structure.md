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
  3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 
--
    3, 3, 3, 3, 3, 3, 3 ;

 ti =
  3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 
--
    3, 3, 3, 3, 3, 3, 3 ;

 gradTe1 =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 gradTi2 =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    0, 0, 0, 0, 0, 0, 0 ;

 flowVr =
  -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, -0, 
--
    NaN, NaN, NaN ;

 flowVz =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    NaN, NaN, NaN ;

 flowVt =
  0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 
--
    NaN, NaN, NaN ;

 Efieldr =
  -0.93250674065663, -0.923541447058642, -0.903635459725053, 
--
    0.791017486407765, 0.792449034010346, 0.793675182828377, 0.794237730470225 ;

 Efieldz =
  -0.566602566607291, -0.486737856795896, -0.686880324054133, 
--
    0.757243669770137, 0.747012219206929, 0.736896723087795, 0.726898109178715 ;

 LConn =
  0.399622589349747, 0.402646750211716, 0.404780089855194, 0.405927360057831, 
--
    0.61166387796402, 0.608564734458923, 0, 0, 0, 0, 0, 0, 0 ;

 sheathDTS =
  0.132228962881514, 0.129747885376856, 0.127266807872198, 0.124785730367539, 
--
    0.20488891419676, 0.205679356764163 ;

 closeGeomIndex =
  20, 19, 21, 22, 23, 24,
--
  0, 1, 34, 33, 32, 31 ;

 closeGeomIndex_sheath =
  20, 19, 21, 18, 17, 11,
--
  0, 1, 2, 3, 4, 5 ;
}

</pre>