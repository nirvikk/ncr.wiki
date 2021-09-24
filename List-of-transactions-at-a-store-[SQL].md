## Check for the list of transactions that have occurred in a store for the specified date ​per POS

### Connect to the Store RS DB `5318SMSSRS001\SQLEXPRESS`
> Password: 2Hard2Guess

### Query

***
`select BusinessUnitId, h.TranId, r.CreationTouchPoint, t.PaidAmount
from tdm ..TranHeader(nolock) as h
left outer join tdm ..TranLogText(nolock) as l on l.TranHeaderIK = h.IK
left outer join tdm ..RetailHeader(nolock) as r on r.TicketIK = h.IK
left outer join tdm ..TranLinkedTran(nolock) as tl on tl.TranHeaderIK = h.IK
left outer join tdm ..TPCollection(nolock) as tc on tc.IK = h.CollectionIK
left outer join tdm ..RetailTotals(nolock) as t on t.TicketIK = h.IK`<br/>
`where
h.BusinessDate = '2021-09-24'
​-- and r.CreationTouchPoint = '002'`<br/>
`and r.CreationTouchPoint is not null
and h.IsTrainingMode = 0
--and TranId = 6229
--and t.PaidAmount > 20`<br/>
`and r.TranStatus in ('4', '9','10' )
order by h.TranId`