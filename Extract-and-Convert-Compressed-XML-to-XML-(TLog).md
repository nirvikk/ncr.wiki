## Get transaction information
### Connect to relevant TDM DB:
* **TDM**: SUP, BWS, Metro
* **TDM2**: Big W, Pet
* **TDM3**: PEL, DM​
### Run the following query:
`select tc.BusinessUnitId, r.ExternalTranId, h.StartDateTime, h.EndDateTime, h.CreatedDate, tc.TouchPointId, TranStatus, tl.LinkedTouchPointId, tl.LinkedTranId, TranId, l.CompressedXML
from tdm ..TranHeader(nolock) as h
left outer join tdm..TranLogText(nolock) as l on l.TranHeaderIK=h.IK
left outer join tdm..RetailHeader(nolock) as r on r.TicketIK=h.IK
left outer join tdm..TranLinkedTran(nolock) as tl on tl.TranHeaderIK=h.IK
left outer join tdm..TPCollection(nolock) as tc on tc.IK=h.CollectionIK`<br/>
`where tc.BusinessUnitId = 'XXXX'
--where tc.BusinessUnitId in ('XXXX','XXXX')`<br/>
`and TranId = XXXX
and h.BusinessDate = (SELECT CAST( GETDATE() AS Date ))
and tc.TouchPointId = 'XXX'`<br/>
`--and h.StartDateTime between 'YYYY-MM-DD HH:MM' and 'YYYY-MM-DD HH:MM'
--and TranStatus in (4) --4(normal), 9(Resumed), 10(Returned), 13(Suspended), 19(Void)`<br/>
`order by TranId`
### Copy data from **CompressedXML** column
![CompressedXML](https://github.com/nirvikk/ncr/blob/master/CompressedXML.png)
***
## Convert compressed data to XML (Tlog)
* Launch `ConvertCompressedXML.exe` from `Y:\Tools` folder in **Terminal Server 2**
* Paste the data from above to the field and press `Convert To XML`
* Save **XML Result** into a text editor

