`#!/bin/sh

cat stat.nau.d | gawk '{print $3,$2,$1}' > stat.nau
cat stat.au.d | gawk '{print $3,$2,$1}' > stat.au

psfile=fig/map.ps
R=110/160/-45/-10
J=B135/-25/-36/-18/5i

evlo=131.9755
evla=-25.9665

# set GMT default
gmtset FONT_ANNOT_PRIMARY 12p

# plot the basemap 
pscoast -J$J -R$R -K -B10/5 -I1 -W1/1p -N1/red -N2 \
	-A500 -Gwhite -Slightblue -Cblue \
	-FAU.NSW,AU.QLD,AU.SA,AU.TAS,AU.VIC,AU.WA,AU.ACT,AU.NT \
	-P -Xc -Yc --FORMAT_GEO_MAP=dddF > $psfile

# event location or hypocentre
psxy -J$J -R$R -O -K -Sa0.15i -Gyellow << EOF >> $psfile
$evlo $evla
EOF

while read line
do
	sta=`echo $line | awk '{print $3}'`
	stla=`echo $line | awk '{print $2}'`
	stlo=`echo $line | awk '{print $1}'`
	gmt project -C$evlo/$evla -E$stlo/$stla -G10 -Q > great_circle.xyp
	gmt psxy -J$J -R$R -K -O -W0.8,blue -Gblue great_circle.xyp  >> $psfile

	stlo=`echo $line | awk '{print $1+2}'`
	stla=`echo $line | awk '{print $2+1}'`
	echo $stlo $stla $sta | pstext -J$J -R$R -K -O -F+f8,blue >> $psfile
done < stat.au

while read line
do
	sta=`echo $line | awk '{print $3}'`
	stla=`echo $line | awk '{print $2}'`
	stlo=`echo $line | awk '{print $1}'`
	gmt project -C$evlo/$evla -E$stlo/$stla -G10 -Q > great_circle.xyp
	gmt psxy -J$J -R$R -K -O -W0.8,red -Gblue great_circle.xyp  >> $psfile
	
	stlo=`echo $line | awk '{print $1+2}'`
	stla=`echo $line | awk '{print $2+1}'`
	echo $stlo $stla $sta | pstext -J$J -R$R -K -O -F+f8,red >> $psfile
done < stat.nau


# plot station
psxy -J$J -R$R -O -K -Sd0.1i -Gblue stat.au >> $psfile
psxy -J$J -R$R -O -Sd0.1i -Gred stat.nau >> $psfile

# convert ps file to jpeg
for file in `ls fig/*.ps`
do
	ps2raster -A -P $file
done

`