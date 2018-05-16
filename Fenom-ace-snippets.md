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
name fenom_extends
tabTrigger $ext
	<\$extends '${1}'$>${2}
name fenom_extends2
trigger \$ext\s(\S+)
	<\$extends '${M1}'$>${1}
name fenom_block
tabTrigger $bl
	<\$block '${1}'$>
		${2}
	<$/block$>
name fenom_block2
trigger \$bl\s(\S+)
	<\$block '${M1}'$>
		${1}
	<$/block$>
name fenom_for
tabTrigger $for
	<\$for \$${1}=${2} to=${3}${4}$>
		${5}
	<$/for$>
	
$for		<$for $><$/for$>
	$each		<$foreach$><$/foreach$>



	
	
#fenom resource fields
name fenom_res1
trigger \$res(\d+)
	<\$'${M1}'|resource:'${1}'$>
name fenom_res2
trigger \$res(\d+)-(\S+)
	<\$'${M1}'|resource:'${M2}'$>${1}
name fenom_res_pt
trigger \$res(\d+)-pt
	<\$'${M1}'|resource:'pagetitle'$>${1}
name fenom_pagetitle
tabTrigger $pt
	<$\$modx->resource->pagetitle$>${1}

	
	
name modx_if
tabTrigger +if
	[[+phx:input=`${1}`:is=`${2}`:then=`${3}`:else=`${4}`]]
name modx_pagetitle
tabTrigger *pg
	[[*pagetitle]]
	
	
	Комментарии
	$res 9 pagetitle	<$'9'|resource:'pagetitle'$>
	$tv image	<$''|resource:'tv.image'$>
	
	$var v		<$var $v=$>
	$var> v		<$var $v$><$/var$>
	$sn snippet <$'snippet'|snippet:[]$>
	
	
	$switch		<$switch$><$case$><$default$><$/switch$>
	
	$lt 		longtitle
	$mt 		menutitle
	$tpl 		template
	$con		content
	$f			isfolder
	$s			searchable
	$mh			menuhide
	$pb			publishedon
	
	
	
trigger \(?f\(
endTrigger \)?
snippet f(
	(function(${1}) {
		${0:${SELECTED_TEXT:/* code */}}
	}(${1}));
	
snippet ===
regex /^/=+/=*//
	${PREV_LINE/./=/g}

	${0}
	
	
snippet fenom_res
regex /^\s*/\$res/\d/\s+/
	<\$'${M1}'|resource:'pagetitle'$>
	
name fenom_res
trigger \$res\s\d
	<\$'${M1}'|resource:'pagetitle'$>
```