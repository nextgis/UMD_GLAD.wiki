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

### 2.Get tiles list, get metric list (create file metric_list.txt in project folder), calculate extent and rasterize sample data (target/background.shp) 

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
sub trees {
print "building trees\n";
if (-d "$treefolder") {system "del $treefolder\\* /q";} else {mkdir "$treefolder";}

$procnumber=0; $inc=1; 
while ($inc<=$maxtrees) {
$pi_prc=int($inc/$maxtrees*100); print "$pi_prc ...";
push @ClassThreads, threads->create(\&TR, $inc);
++$procnumber;
if ($procnumber==$treethreads or $inc==$maxtrees){
foreach $thread (@ClassThreads)  { $thread->join(); }
@ClassThreads = (); $procnumber=0; }
++$inc; }
sub TR {
open (PARAM, ">param$inc.txt");
print PARAM "datafile = sample$inc\.txt\n";
print PARAM "header = false\n";
print PARAM "catcols = 1\n";
print PARAM "mincut = 1\n";
print PARAM "minsize = 2\n";
print PARAM "mindev = 0.001\n";
print PARAM "split = deviance\n";
close (PARAM);

```

NOTE: Create parameter's file for each tree ($inc)

```perl
@mylog=readpipe ("$treeJ param$inc.txt > $treefolder/tree$inc\.txt");
}
$checktrees=1;
for($inc=1;$inc<=$maxtrees;$inc++){if (!-e "$treefolder/tree$inc\.txt"){$checktrees=0;}}
if ($checktrees==0){
die ("ERROR: could not process trees\n");
}
system("del sample*");
system("del param*");
print " done";
print "\n";
}
```

NOTE: Start tree.exe from Next_GIS/UMD folder



### 6. Analysed trees - used sample*.txt and tree.exe

NOTE: Create files in project directory: tree_analysis.txt, metric_type_analysis.txt - used to estimate variables input 

```perl
###########################################################################
# Tree analysis
sub treeanalysis {
print "\ttree analysis...\n";
open (DAT, "metric_list.txt");
@metr=<DAT>; foreach (@metr) {chomp;} $temp = shift(@metr);
$number=$maxtrees;
$folder=$treefolder;

# Make node tables
for($treex=1;$treex<=$number;$treex++) { #loop for trees START
open (INP, "$folder/tree$treex.txt");
open (TEMP, ">temp.txt");
my @allinp=<INP>; close (INP);
$num=@allinp; $inc=0; $stop=0;
while ($stop < 1) {
$line = @allinp[$inc];
if ($line eq "	 * denotes terminal node\n") {$stop=1;}
++$inc; if ($inc>$num){die;}}

$line = @allinp[$inc];
($node,$metric,$temp2,$deviance,$temp3)=split('\ +',$line); $node =~ s/\)//;
print TEMP "$node,root,$deviance,0\n";
++$inc;

while ($inc < $num) { #create table START
$line = @allinp[$inc];
($temp1,$node,$metric,$sign,$rule,$temp2,$deviance,$temp3)=split('\ +',$line);
$node =~ s/\)//;
$find=index($line,"*");
$terminal=0; if ($find > 0) {$terminal=1;}
if ($terminal==1 and $deviance<0){$deviance=$deviance*-1;}
print TEMP "$node,$metric,$deviance,$terminal\n";
++$inc; } #create table END
close (TEMP);
open (TMP1, "temp.txt");
open (TMP2, ">table$treex.txt");
my @allinp=<TMP1>;
$num=@allinp;
$inc=0;

while ($inc < $num) { #tree loop START
$line = @allinp[$inc]; $line =~ s/\n//;
($node,$metric,$dev,$terminal)=split(',',$line);
if ($terminal==1){print TMP2 "$node,$metric,0,0,0\n";}
else { #if node not terminal START
$nch1=$node*2; $nch2=$node*2+1; $ch1dev=0; $ch2dev=0;
$inc1=$inc;
while ($inc1 < $num) { #search child START
$line1 = @allinp[$inc1];
$line1 =~ s/\n//;
($node1,$metric1,$dev1)=split(',',$line1);
if ($node1==$nch1) {$ch1dev=$dev1; $chmetric=$metric1;}
if ($node1==$nch2) {$ch2dev=$dev1;}
++$inc1; } #search child END
print TMP2 "$node,$chmetric,$dev,$ch1dev,$ch2dev\n";
} #if node not terminal END
++$inc; } #tree loop END
close (TMP2); } #loop for trees END
close (TMP1);

# Analyse node tables - create output table
open (TEMP, ">out.txt");
for($treex=1;$treex<=$number;$treex++) { #loop for tables START
open (INP, "table$treex.txt");
my @allinp=<INP>;
$line = @allinp[0];
$line =~ s/\n//;
($node,$metric1,$dev,$ch1dev,$ch2dev)=split(',',$line);
print TEMP "root\t $treex\t $dev\n";
close (INP);} #loop for tables END

$count=@metr; $incount=0; 
while ($incount < $count) { #loop for metrix START
$line=@metr[$incount];chomp($line);($name,$fullname)=split('\t',$line);
for($treex=1;$treex<=$number;$treex++) { #loop for tables START
$met=0;
open (INP, "table$treex.txt"); my @allinp=<INP>; $num=@allinp;
$inc=0;
while ($inc < $num) { #loop in table START
$line1 = @allinp[$inc];
$line1 =~ s/\n//;
($node,$metric1,$dev,$ch1dev,$ch2dev)=split(',',$line1);
$deviance=$dev-$ch1dev-$ch2dev;
if ($metric1 eq $name){$met=$met+$deviance;}
++$inc;} #loop in table END

print TEMP "$name\t $treex\t $met\n";
close (INP);} #loop for tables END
++$incount;} #loop for metrix END
close (TEMP);

# Analyse output table - create report
open (TEMP, "out.txt");
open (OUT, ">tree_report.txt");
my @data=<TEMP>;
print OUT "metric_ID\tmetric_name\tdeviance(decrease)\tpercent_decrease_of_root\n";
$count=@metr; $incount=0;
$inc1=0; $root=0;
while ($inc1 < $number) {
$line2 = @data[$inc1];
$line2 =~ s/\n//;
($name,$treex,$met)=split('\t',$line2);
$met =~ s/\ //;
$root=$root+$met;
++$inc1; }
$averoot=$root/$number;
print OUT "root\t\t$averoot\tNA\n";

while ($incount < $count) {
$instart=($incount+1)*$number;
$inend=$instart+$number;
$met1=0;
while ($instart < $inend) {
$line3 = @data[$instart];
$line3 =~ s/\n//;
($name,$treex,$met)=split('\t',$line3);
$met =~ s/\ //;
$met1=$met1+$met;
++$instart;}
$met1=$met1/$number;
$avemet=$met1/$averoot*100;
$line=@metr[$incount]; ($name1,$fullname)=split('\t',$line);
print OUT "$name\t$fullname\t$met1\t$avemet\n";
++$incount;}

close (OUT); close (TEMP); close (INP);
system("del table*.txt");
system("del temp.txt");
system("del out.txt");

#metric type analysis
open (DAT, "tree_report.txt");
@data=<DAT>;
close (DAT);
$header = shift(@data); $header = shift(@data); foreach (@data) {chomp;}

for $metric (@mainlist){
for $line (@data) {
($temp1,$name,$temp2,$value)=split('\t',$line);
$name =~ s/_3x3//;
if ($name eq $metric){
if (exists $hash{$metric}){$hash{$metric}=$hash{$metric}+$value;}
else {$hash{$metric}=$value;}
}}}

for $metric (@list16s){
for $line (@data) {
($temp1,$name,$temp2,$value)=split('\t',$line);
$name =~ s/_3x3//;
if ($name eq $metric){
if (exists $hash{$metric}){$hash{$metric}=$hash{$metric}+$value;}
else {$hash{$metric}=$value;}
}}}

for $metricline (@diff){
($metric,$in1,$in2)=split(',',$metricline);
for $line (@data) {
($temp1,$name,$temp2,$value)=split('\t',$line);
$name =~ s/_3x3//;
if ($name eq $metric){
$hash{$in1}=$hash{$in1}+$value/2;
$hash{$in2}=$hash{$in2}+$value/2;
}}}

open (OUT, ">metric_type_analysis.txt");
foreach $key (sort {$hash{$a} cmp $hash{$b}} keys %hash) {print OUT "$key\t$hash{$key}\n";}
close (OUT);
}
```


### 7. Classification - write class_class.cpp for tiles classification and compile


```perl
print "classification...\n";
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
#include <string>
#include <gdal_priv.h>
#include <cpl_conv.h>
#include <ogr_spatialref.h>
using namespace std;

NOTE: For each tiles metrics loads in memory

foreach (@mainlist){
print OUT"
filename=\"$cmetrics\\\\\"+tilename+\"\\\\$_\.tif\";
//TEMPIN.open(filename.c_str(), ios::binary); if(!TEMPIN) {cout << \"error reading $_\" <<endl; exit (1);}
//for(y=0; y<ysize; y++) {for(x=0; x<xsize; x++) {$_\[x][y]=(int) TEMPIN.get();}} TEMPIN.close();

INGDAL = (GDALDataset *) GDALOpen( filename.c_str(), GA_ReadOnly ); INBAND = INGDAL->GetRasterBand(1);
INBAND->RasterIO(GF_Read, 0, 0, xsize, ysize, $_, xsize, ysize, GDT_Byte, 0, 0); GDALClose(INGDAL);
```

```perl
$metnumber=2;
$inc=0; foreach (@mainlist){print OUT "array[$metnumber] = $_\[x][y]\;\n"; ++$metnumber; }
$inc=0; foreach (@diff){($out,$in1,$in2)=split('\,',$_); print OUT "array[$metnumber] = $out\[x][y]\;\n"; ++$metnumber; print OUT "array[$metnumber] = avediff[$inc]\;\n"; ++$inc; ++$metnumber; print OUT "array[$metnumber] = avediff5[$inc]\;\n"; ++$metnumber;}
foreach (@list16s) {print OUT "array[$metnumber] = $_\[x][y]\;\n"; ++$metnumber;}

$inc=0; foreach (@list16u) {print OUT "array[$metnumber] = $_\[x][y]\;\n"; ++$metnumber; print OUT "array[$metnumber] = avemain[$inc]\;\n"; ++$inc; ++$metnumber; print OUT "array[$metnumber] = avemain5[$inc]\;\n"; ++$metnumber;}
foreach (@list32r) {print OUT "array[$metnumber] = $_\[x][y]\;\n"; ++$metnumber;}
```
NOTE: making output file and set median of trees result as output

```perl
for($inc=1;$inc<=$maxtrees;$inc++){print OUT"result[$inc-1] = tree$inc(array)\;\n";}
print OUT"
std::sort(result, result + $maxtrees);

output[x][y]=result[medposition];
}
else {output[x][y]=0;}
}}
filename=tilename+\"\.out\";
outfile.open(filename.c_str(), ios::binary); if(!outfile) {cout << \"error making output file\" <<endl; exit (1);} 
for(y=$tilebuffer; y<ysize-$tilebuffer; y++) {for(x=$tilebuffer; x<xsize-$tilebuffer; x++) {outfile.put(output[y][x]);}}
outfile.close();
return 0;
}
";
```

NOTE: Applying the trees

```perl
for($inc=1;$inc<=$maxtrees;$inc++){
print OUT"int tree$inc(double inparam[$metcount])
{
";

open (DAT1, "$treefolder\\tree$inc\.txt");
@tree=(<DAT1>);
close (DAT1);
$flag=0;
foreach (@tree) {
$line = $_; 
$fl=(substr $line, 0, 1);
if ($fl eq 1) {$flag=1; next;}
if  ($flag eq 1) {
#print $fl;
chomp($line);
#print $line;
 @line1=split(/\)/, $line);
# print @line1[1];
 @line2=split(' ', @line1[1]);
 if (@line1[0]%2==0) {print OUT ("if")} else {
			until (@line1[0]>$pr_node) {print OUT "}"; $pr_node=($pr_node-1)/2;}
			print OUT " else if";}
$pr_node=@line1[0];
$tempname=@line2[0];
$tempname =~ s/X//g;
$tempname=$tempname*1+1;
$tempname="inparam\[".$tempname."\]";
 print OUT" ($tempname @line2[1] @line2[2]) {";
 if (@line1[2] eq " *") {
 $proc=substr @line2[6], 1, 10 ;
 #print $proc;
 $proc=1+int((1-$proc*1)+0.5);
 print OUT "return($proc);} \n";
 }
else {print OUT "\n";} 
}}
until (7>$pr_node) {print OUT "}"; $pr_node=($pr_node-1)/2;}
print OUT "return 0\;\}\n";
}
close (OUT);
```
NOTE: Compile and start using threads

```perl
system("$cpp -I\"C:/NextGIS_QGIS/GDAL/include\" -L\"C:/NextGIS_QGIS/GDAL/lib\" class.cpp -o class.exe -Wl,--stack,$memsize -static -lgdal");
if (!-e "class.exe") {die "ERROR: C++ make samples (compiler failure)";}

print "\tprocessing...\n";
$procnumber=0; $threadinc=0; 
$pi_total=@tilelist; $pi_counter=1;
foreach $tile (@tilelist) {
$pi_prc=int((($pi_counter - 0.5)/$pi_total)*100); print "$pi_prc ...";
push @ClassThreads, threads->create(\&class_thread, $tile); ++$procnumber;
if ($procnumber==$threads or $threadinc==$#tilelist){foreach $thread (@ClassThreads)  {$thread->join();} @ClassThreads=(); $procnumber=0;}
++$threadinc; ++$pi_counter;} 
sub class_thread {system("class.exe $tile");}
system("del class.cpp"); system("del class.exe");
foreach $tile (@tilelist) {if (!-e "$tile.out"){die "ERROR: classification failure on $tile";}}
print "done";
print "\n";

```

### 8. Build out.vrt and exit

```perl
print "Creating result file (out.vrt)...\n";
open (DAT1, "$metrics\\@tilelist[0]\\metric8u.vrt");
foreach (<DAT1>) {
#print $_;
if ((substr $_, 0, 5) eq "<SRS>"){
chomp($_);
$projectstring=$_;
last;
}}
close (DAT1);





open (OUT, ">$resultfile");
$xsize=($hmax-$hmin+1)*$tileside;
$ysize=($vmax-$vmin+1)*$tileside;
$ulx=$ulxgrid+$hmin*$tileside*$pixelsize;
$uly=$ulygrid-$vmin*$tileside*$pixelsize;
print OUT "<VRTDataset rasterXSize=\"$xsize\" rasterYSize=\"$ysize\">
<GeoTransform>$ulx, $pixelsize, 0, $uly, 0, -$pixelsize</GeoTransform>
$projectstring\n";
#$i=1; 
print OUT "<VRTRasterBand dataType=\"Byte\" band=\"1\">\n";
foreach $tile (@tilelist) {

$h=substr $tile,0,3; $v=substr $tile,4,3;
$x=($h-$hmin)*$tileside; $y=($v-$vmin)*$tileside;

print OUT"
    <SimpleSource>
      <SourceFilename relativeToVRT=\"1\">$tile.out</SourceFilename>
      <SourceBand>1</SourceBand>
      <SourceProperties RasterXSize=\"$tileside\" RasterYSize=\"$tileside\" DataType=\"Byte\" BlockXSize=\"$tileside\" BlockYSize=\"1\" />
      <SrcRect xOff=\"0\" yOff=\"0\" xSize=\"$tileside\" ySize=\"$tileside\" />
      <DstRect xOff=\"$x\" yOff=\"$y\" xSize=\"$tileside\" ySize=\"$tileside\" />
    </SimpleSource>
";}
print OUT "</VRTRasterBand>\n";
#$i++;
print OUT "</VRTDataset>\n";
close (OUT);
print "Building overview images... \n";
system("gdaladdo $resultfile 16 32 64 128 256 512 1024 2048");
}
```
