### simpleSurfaceModel8ev.nc examples/pointPlane/3d/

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

### piscesSurfaceModelSimpleEckstein_final_highFlux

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
