### 1.Read settings from settings.ini (created on the first stage)

```ini
[general]
projectname = Test #name
projpath = c:\test #path to the project directory
metricspath = c:\test\metrics #path to the directory contains metrics in tiles subfolders 
cpp = C:\NextGIS_QGIS\MinGW\bin\x86_64-w64-mingw32-g++.exe #path to compilier
treeJ=C:\NextGIS_QGIS\UMD\tree.exe #path to tree builder
threads = 1 # number of parallel processes (depends of processers number)
treethreads = 7 # number of parallel processes for trees (depends of processers number)
memsize = 1600000000 #memory allocation
sampling = 20 #sampling rate (in %) for each tree
maxtrees = 7 #maximum number of trees
ulxgrid = 73095 #upper left corner x (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
ulygrid = 5439495 #upper left corner y (in projection units) !!!NOT USED IN LAST UMD METRIC VERSION 
tileside = 2000 #tile size in pixels !!!IN LAST VERSION 4000
tilebuffer = 2 #tile buffer 
pixelsize = 30 #pixel size !!!IN LAST VERSION in decimal degree units (0.00025)
ignore pf flags = 13,14,15 #[optional] ignore water/permanent snow and some other mask
tiles = c:\test\metrics\001_002 #[optional] select special tiles
metrics = av90max_b5,av90max_b4,av90max_b3 #[optional] select special list of used metrics 
maskfile = c:\test\mask #[optional] mask file
resultfile = c:\test\out.vrt #[optional] result .vrt files 
maskclass = 2 #[optional] mask value
```

### 2.Get tiles list, get metric list, calculate extent and rasterize sample data (target/background.shp) 

```perl
@tilelist=readpipe("dir $metrics /A:D /O:N /B"); foreach (@tilelist) {chomp;} #read metric dir
...
# if not specific metric list exist, used default metrics from /config folder
$list="
";
if (-e "config/metric16u.txt") {
	open (DAT, "config/metric16u.txt") or return "no 16-bit u metrics list file";
	while (<DAT>){
		chomp($_);
		push (@list16u,$_);
		}
	close (DAT);
	$num16u=@list16u;
	}
 else {print ("Using default 16-bit u metrics list");
@list16u=split('\n',$list); shift(@list16u); $num16u=@list16u;}
#metric lists stored in .txt
open (OUT, ">metric_list.txt");
print OUT"X1\ttraining\n"; $inc=2;
foreach (@mainlist){print OUT "X$inc\t$_\n"; ++$inc;}
foreach (@diff){($out,$in1,$in2)=split('\,',$_); print OUT "X$inc\t$out\n"; ++$inc; print OUT "X$inc\t$out\_3x3\n"; ++$inc; print OUT "X$inc\t$out\_5x5\n"; ++$inc;}
foreach (@list16s) {print OUT "X$inc\t$_\n"; ++$inc;}
foreach (@list16u) {print OUT "X$inc\t$_\n"; ++$inc; print OUT "X$inc\t$_\_3x3\n"; ++$inc; print OUT "X$inc\t$_\_5x5\n"; ++$inc;}
foreach (@list32r) {print OUT "X$inc\t$_\n"; ++$inc;}
close (OUT);
```
NOTE: metrics has different data types (16 short,16 uint etc), Also created differens between metric list (@diff), for example: diffmedfirst_NDVI= medfirst_NDVI-medlast_NDVI 

```perl
for my $tile (@tilelist)
{
$h=substr $tile,0,3; # push(@harray, $h);
$v=substr $tile,4,3; #push(@varray, $v);
#print "$hmin, $vmin, $hmax, $vmax\n";
print "Rasterize background samples for $tile tile.\n";
$ulx=$ulxgrid+$h*$tileside*$pixelsize;
$uly=$ulygrid-$v*$tileside*$pixelsize;
$lrx=$ulx+$tileside*$pixelsize;
$lry=$uly-$tileside*$pixelsize;

print "gdal_rasterize -burn 1 -of EHdr -ot Byte -te $ulx $lry $lrx $uly -ts $tileside $tileside -l background $proj\\background.shp $proj\\$tile.bil  \n";
system("gdal_rasterize -burn 1 -of EHdr -ot Byte -te $ulx $lry $lrx $uly -ts $tileside $tileside -l background $proj\\background.shp $proj\\$tile.bil");
print "Rasterize target samples for $tile tile.\n";
print "gdal_rasterize -burn 2 -l target $proj\\target.shp $proj\\$tile.bil  \n";
system("gdal_rasterize -burn 2 -l target $proj\\target.shp $proj\\$tile.bil");
}
```

### 4. Export trainings - write class.cpp for export trainings and compile
```perl
sub export_training {
$pi_total=@trainiles; $pi_counter=1;
print "exporting training\n";
$procnumber=0; $threadinc=0; 
print "\tcompiling...\n";
open (OUT, ">class.cpp");
print OUT"#include <iostream>
#include <stdio.h>
#include <stdlib.h>
#include <fstream>
#include <sys/stat.h>
#include <math.h>
#include <algorithm>
#include <string.h>
#include <stdint.h>
#include <time.h>
#include <string>
#include <gdal_priv.h>
#include <cpl_conv.h>
#include <ogr_spatialref.h>
using namespace std;
int main(int argc, char* argv[])
GDALAllRegister();  //
GDALDataset  *INGDAL; //
GDALRasterBand  *INBAND; //
//arguments
if (argc != 2){cout << \"wrong argument\" <<endl; exit (1);}
string tilename=argv[1];
string filename;
//counters
int i, k, x, y;
int xloc, yloc;
//randomizer
int rvalue;
srand ( time(NULL) );
//size
int xsize=$side;
int ysize=$side;
int smysize=$smysize;
int bigloop, l1, l2;
long nonull;
int tempval, tempsum, avvalue;
ifstream TEMPIN;
ofstream Y[$maxtrees];
//int avemain[$num16u];
//int avediff[$numdiff];
//int avemain5[$num16u];
//int avediff5[$numdiff];
uint8_t tmp;
//source data
uint8_t training[ysize][xsize]; memset(training, 0, sizeof(training[0][0]) * xsize * ysize);
uint8_t smtraining[smysize][xsize]; memset(training, 0, sizeof(training[0][0]) * xsize * smysize);
uint8_t mask_t[ysize][xsize];
unsigned short pf[smysize][xsize];
foreach (@mainlist){print OUT "uint8_t $_\[smysize][xsize];\n";}
foreach (@diff){($out,$in1,$in2)=split('\,',$_); print OUT "unsigned short $out\[smysize][xsize];\n";}
foreach (@list16s) {print OUT "short $_\[smysize][xsize];\n";}
foreach (@list16u) {print OUT "unsigned short $_\[smysize][xsize];\n";}
foreach (@list32r) {print OUT "float $_\[smysize][xsize];\n";}
```
NOTE: for each tile class.cpp create temporary .txt $tile.sample$ink (where $ink -number of tree) and put data into it
```perl
for($inc=1;$inc<=$maxtrees;$inc++){$kinc=$inc-1;
print OUT"filename=tilename+\"\.sample$inc\";
Y[$kinc].open(filename.c_str()); if(!Y[$kinc]) {cout << \"error making sample$inc\.txt file\" <<endl; exit (1);}
";}
```
NOTE:Read trainings,masks,metrics
```perl
print OUT"
filename=tilename+\"\.bil\";
TEMPIN.open(filename.c_str(), ios::binary); if(!TEMPIN) {cout << \"error reading bil $tile\" <<endl; exit (1);}
for(y=$tilebuffer; y<ysize-$tilebuffer; y++) {for(x=$tilebuffer; x<xsize-$tilebuffer; x++) {training[y][x]=(int) TEMPIN.get();}} TEMPIN.close();
";
if (! $maskfile eq ""){
$maskfile =~ s/\\|\//\\\\/g;
$maskfile=$maskfile . "\\\\";
print OUT"
filename=\"$maskfile\"+tilename+\"\.out\";
TEMPIN.open(filename.c_str(), ios::binary); if(!TEMPIN) {cout << \"error reading mask $tile\" <<endl; exit (1);}
for(y=$tilebuffer; y<ysize-$tilebuffer; y++) {for(x=$tilebuffer; x<xsize-$tilebuffer; x++) {mask_t[y][x]=(int) TEMPIN.get();}} TEMPIN.close();
for(y=$tilebuffer; y<ysize-$tilebuffer; y++) {for(x=$tilebuffer; x<xsize-$tilebuffer; x++) { if (mask_t[y][x]!=$maskclass)  {training[y][x]=0;}}}
";
}
foreach (@list16s){
print OUT"
filename=\"$cmetrics\\\\\"+tilename+\"\\\\$_\.tif\"; 
INGDAL = (GDALDataset *) GDALOpen( filename.c_str(), GA_ReadOnly ); INBAND = INGDAL->GetRasterBand(1);
INBAND->RasterIO(GF_Read, 0, l1, xsize, smysize, $_, xsize, smysize, GDT_Int16, 0, 0); GDALClose(INGDAL);
";}
```

NOTE: Select random samples from trainings (sampling rate ($sampling) set from settings)

```perl
print OUT"for(y=0; y<smysize; y++) {for(x=0; x<xsize; x++) {
if (smtraining[y][x]>0) {
nonull++;
for(k=0; k<$maxtrees; k++){
rvalue=rand() % 100 + 1;
if (rvalue<=$sampling){
";
```
NOTE: Combine all data, finish and compile class.cpp

```perl
print OUT"Y[k]<<(int)smtraining[y][x]";
$inc=0; foreach (@mainlist){print OUT "<<\",\"<<(int)$_\[y][x]";}
$inc=0; foreach (@diff){($out,$in1,$in2)=split('\,',$_); print OUT "<<\",\"<<(int)$out\[y][x]";#<<\",\"<<avediff[$inc]<<\",\"<<avediff5[$inc]"; 
++$inc;}
foreach (@list16s) {print OUT "<<\",\"<<$_\[y][x]";}
$inc=0; foreach (@list16u) {print OUT "<<\",\"<<$_\[y][x]";#<<\",\"<<avemain[$inc]<<\",\"<<avemain5[$inc]"; 
++$inc; }
foreach (@list32r) {print OUT "<<\",\"<<$_\[y][x]";}
print OUT"
<<endl;
}}}}}
}
";
print OUT"
for(k=0; k<$maxtrees\; k++){Y[k].close();}
//cout << endl ;
//cout << nonull ;
//cout << endl ;
return 0;
}
";
close (OUT);
system("$cpp -I\"C:/NextGIS_QGIS/GDAL/include\" -L\"C:/NextGIS_QGIS/GDAL/lib\" class.cpp -o class.exe -Wl,--stack,$memsize -static -lgdal");
if (!-e "class.exe") {die "ERROR: C++ make samples (compiler failure)";}
```

### 5. Build trees - used sample*.txt and tree.exe

```perl
```

```perl
```

### 6. Analysed trees - used sample*.txt and tree.exe

```perl
```

```perl
```

### 7. Classification - write class_class.cpp for tiles classification and compile

```perl
```

```perl
```

### 8. Build out.vrt and exit

```perl
```

```perl
```
