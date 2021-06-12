## Check for the list of transactions that have occurred in a store for the specified date ​per POS

### Use relevant 'TDM' database on HQ `NCDWR10DBP2SQ1\STORETRN`, and 'TDM' database on RS.
* TDM: SUP, BWS, Metro
* TDM2: Big W, Pet
* TDM3: DM​, PEL

### Query

***
`select h.TranId, r.CreationTouchPoint, t.PaidAmount
from tdm ..TranHeader(nolock) as h
left outer join tdm ..TranLogText(nolock) as l on l.TranHeaderIK = h.IK
left outer join tdm ..RetailHeader(nolock) as r on r.TicketIK = h.IK
left outer join tdm ..TranLinkedTran(nolock) as tl on tl.TranHeaderIK = h.IK
left outer join tdm ..TPCollection(nolock) as tc on tc.IK = h.CollectionIK
left outer join tdm ..RetailTotals(nolock) as t on t.TicketIK = h.IK`<br/>
`where BusinessUnitId = '1665'
and h.BusinessDate = '2019-03-18'
​and r.CreationTouchPoint = '002'`<br/>
`and r.CreationTouchPoint is not null
and h.IsTrainingMode = 0
--and TranId = 6229
--and t.PaidAmount > 20`<br/>
`and r.TranStatus in ('4', '9','10' )
order by h.TranId`