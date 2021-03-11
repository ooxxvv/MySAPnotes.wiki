Tcode
---------------
 * **/IWFND/MAINT_SERVICE** => 請見 [[IWFND_MAINT_SERVICE]]

Function
--------------------
 * [[RSEQ_NAT_GENERATION]]

URL for BW Query via OData service
------------------------------------------
 * No Parameters
   * /sap/opu/odata/sap/[QueryName]_SRV/?$format=xml
 * With Parameters
   * /sap/opu/odata/sap/[QueryName]_SRV/[QueryName]([VariableName]='[VariableValue]')/Results/?$format=xml
 * Date Time Parameters
   * /sap/opu/odata/sap/[QueryName]_SRV/[QueryName]([VariableName]=datetime'YYYY-MM-DDTHH:mm:ss')/Results/?$format=xml
