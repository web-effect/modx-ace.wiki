```
#fenom tags
name fenom
tabTrigger <$
	<\$${1}$>
name fenom_tag
trigger <\$(\S+)
	<\$${M1}$>
name fenom_tag_closed
trigger <\$(\S+)>
	<\$${M1}$>
		${1}
	<$/${M1}$>
name fenom_if
tabTrigger $if
	<\$if ${1}$>
		${2}
	<$/if$>
	${3}
name fenom_if_cond
trigger \$if\s(\S+)
	<\$if ${M1}$>
		${1}
	<$/if$>
	${2}
name fenom_ifel
tabTrigger $ifel
	<\$if ${1}$>
		${2}
	<\$else$>
		${3}
	<$/if$>
	${4}
name fenom_ifel_cond
trigger \$ifel\s(\S+)
	<\$if ${M1}$>
		${1}
	<\$else$>
		${2}
	<$/if$>
	${3}
name fenom_include
tabTrigger $inc
	<\$include '${1}'$>${2}
name fenom_include2
trigger \$inc\s(\S+)
	<\$include '${M1}'$>${1}
name fenom_include3
trigger \$inc\s(\S+)\[(.+)\]
	<\$include '${M1}' ${M2}$>${1}
name fenom_insert
tabTrigger $ins
	<\$insert '${1}'$>${2}
name fenom_insert2
trigger \$ins\s(\S+)
	<\$insert '${M1}'$>${1}
extends
```