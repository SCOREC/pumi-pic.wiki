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