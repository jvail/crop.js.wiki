### option 1:

**userinput**: 
 * sand & clay & organic matter %
 * stone content
 * ld, Effektive Lagerungsdichte (Klasse 1 - 5)

**procedure**:
 * get KA5 texture class
   * input: sand & clay %
   * function: Tools::texture2KA5
 *  calculate raw density (Trockenrohdichte)
   * input: clay & ld
   * function: Tools::ld_eff2trd
 * calculate bulk density
   * input: clay & raw density
   * function: `_vs_SoilRawDensity + (0.009 * 100 * vs_SoilClayContent)) * 1000`;
 * calculate field capacity, saturation and wilting point
    * input: texture class, raw density, stone content, organic matter 
    * functions: soilCharacteristicsKA5, readPrincipalSoilCharacteristicData, readSoilCharacteristicModifier 
 * get CapillaryRiseRates
    * input: texture class (groundwater distance? constant (user input) or variable?)
