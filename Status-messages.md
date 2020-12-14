# Xml Status Messages

The App will send the following status messages:

## REQUEST RECEIVED

`<?xml version="1.0" encoding="utf-8"?>
<TransmissionResult xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" TransmissionId="2019_9_16_11_26" xmlns="urn:ZIV-schema">
  <Version>2.00</Version>
    <Instrument>
      <Manufacturer>MRU GmbH</Manufacturer>
    </Instrument>
    <TransmissionState>STATE_OK</TransmissionState>
</TransmissionResult>`

## USER CANCELED

`<?xml version="1.0" encoding="utf-8"?>
<SingleResult xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" TransmissionId="2019_9_16_11_26" xmlns="urn:ZIV-schema">
  <Version>2.00</Version>
  <TransmissionState>STATE_ERROR</TransmissionState>
  <ErrorText>User canceled</ErrorText>
</SingleResult>`

## PENDING STATE

`<?xml version="1.0" encoding="utf-8"?>`
`<TransmissionResult xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" TransmissionId="2019_9_16_11_5" xmlns="urn:ZIV-schema">`
  `<Version>2.00</Version>`
  `<Instrument>`
    `<Manufacturer>MRU GmbH</Manufacturer>`
  `</Instrument>`
  `<TransmissionState>STATE_PENDING</TransmissionState>`
`</TransmissionResult>`

## MEASUREMENT COMPLETED

`<?xml version="1.0" encoding="utf-8"?>
<SingleResult xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" TransmissionId="2019_9_16_11_5" xmlns="urn:ZIV-schema">
<Version>2.00</Version>
<Instrument>
<Manufacturer>MRU GmbH</Manufacturer>
<Type>10849</Type>
<SerialNumber>666772</SerialNumber>
<InstrumentId>MRAV00666772NEU1215</InstrumentId>
</Instrument>
<Fireplace>
<Fuel FuelId="FUEL_WOOD">
<Name>Holz trocken</Name>
<O2Ref>13</O2Ref>
</Fuel>
<OilGasMeasurement>
<Date>2019-09-16</Date>
<Time>11:05:30</Time>
<InstrumentId>MRAV00666772NEU1215</InstrumentId>
<O2Ref>13</O2Ref>
<O2 Unit="UNIT_VOL_PERCENT">20.56</O2>
<CO2 Unit="UNIT_VOL_PERCENT">0.4</CO2>
<CO_Dil Unit="UNIT_PPM">0</CO_Dil>
<NO_Dil Unit="UNIT_PPM">0.6</NO_Dil>
<NOx_Dil Unit="UNIT_PPM">0.7</NOx_Dil>
<CO_Norm Unit="UNIT_PPM">0</CO_Norm>
<NO_Norm Unit="UNIT_PPM">0</NO_Norm>
<NOx_Norm Unit="UNIT_PPM">0</NOx_Norm>
<T_Flue Unit="UNIT_NONE" Error="ERR_NOT_VALID">0</T_Flue>
<T_Air Unit="UNIT_NONE" Error="ERR_NOT_VALID">0</T_Air>
<Q_Flue Unit="UNIT_NONE" Error="ERR_NOT_VALID">0</Q_Flue>
<P_Draft Unit="UNIT_HPA">-0.02</P_Draft>
<Lambda Unit="UNIT_NONE" Error="ERR_NOT_VALID">0</Lambda>
<T_Dew Unit="UNIT_DEG_C">13.4</T_Dew>
<Efficiency Unit="UNIT_NONE" Error="ERR_NOT_VALID">0</Efficiency>
</OilGasMeasurement>
</Fireplace>
<TransmissionState>STATE_OK</TransmissionState>
</SingleResult>`

