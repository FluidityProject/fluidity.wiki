As well as using Plotter, Mayavi and ParaView to view the output of fluidity, they can be used for more detailed analysis...

##  Where to find diagnostic tools

There are three main places to look for diagnostics to use post-processing:

* running 'make fltools' on the command line in the top directory of the Fluidity source tree will compile a set of tools the binary files of which can be found in the <path_to_fluidity>/bin directory
* <path_to_fluidity>/tools contains python scripts that can be run on the command line
* <path_to_fluidity>/python/fluidity/diagnostics contains python modules that can be imported and used with python.fluidity.diagnostics.modulename

See the manual for documentation of the diagnostic tools and Diagnostics for post-processing Fluidity output for information on where new diagnostic tools should be put.

## Using VTK to generate scatter plots

Gareth has added something to the vtkdiagnostic which allows you to save fluidity data as stdout. This means that you can grab the positions of the nodes, velocity vectors, and scalar data, and look at it elsewhere (e.g. in matlab!). Below are a couple of shell scripts which use this progam to loop through a time series of fluidity output.

### A sample script for running vtkdiagnostic on serial results

````
#!/bin/bash

vtkdiagnostic="/home/lucy/fluidity/source/bin/vtkdiagnostic-i686-linux-gnu"
diagnosticArguments1=" --node-positions"
diagnosticArguments2=" --vtk-arrays=Velocity"
diagnosticArguments3=" --vtk-arrays=Temperature"

dumpname="HF_comp_CON_8000"

startdumpnumber=1
enddumpnumber=48
dumpnumber=${startdumpnumber}
for ((dumpnumber=$startdumpnumber; dumpnumber <= $enddumpnumber; dumpnumber++))
do
    fl2vtu ${dumpname} ${dumpnumber}
        outputFile1="${dumpname}_${dumpnumber}_nodes.dat"
        outputFile2="${dumpname}_${dumpnumber}_velocity.dat"
        outputFile3="${dumpname}_${dumpnumber}_temps.dat"

          $vtkdiagnostic --input ${dumpname}_${dumpnumber}.vtu \
            $diagnosticArguments1 \
         >> ${outputFile1}

     $vtkdiagnostic --input ${dumpname}_${dumpnumber}.vtu \
            $diagnosticArguments2 \
         >> ${outputFile2}  	  

     $vtkdiagnostic --input ${dumpname}_${dumpnumber}.vtu \
            $diagnosticArguments3 \
         >> ${outputFile3}
done
````

### A sample script for running vtkdiagnostic on parallel results

````
#!/bin/bash

vtkdiagnostic="/home/lucy/fluidity/source/bin/vtkdiagnostic-i686-linux-gnu"
diagnosticArguments1=" --node-positions"
diagnosticArguments2=" --vtk-arrays=Velocity"
diagnosticArguments3=" --vtk-arrays=Temperature"

dumpname="HF_comp_COM_8000-G"

startdumpnumber=1
enddumpnumber=48
dumpnumber=${startdumpnumber}

for ((dumpnumber=$startdumpnumber; dumpnumber <= $enddumpnumber; dumpnumber++))
do
    fl2vtu ${dumpname} ${dumpnumber}
        startPartition=0
        endPartition=3
        outputFile1="${dumpname}_${dumpnumber}_nodes.dat"
        outputFile2="${dumpname}_${dumpnumber}_velocity.dat"
        outputFile3="${dumpname}_${dumpnumber}_temps.dat"

        for ((partition=$startPartition; partition <= $endPartition; partition++))
        do
        $vtkdiagnostic --input ${dumpname}_${dumpnumber}_${partition}.vtu \
            $diagnosticArguments1 \
         >> ${outputFile1}

     $vtkdiagnostic --input ${dumpname}_${dumpnumber}_${partition}.vtu \
            $diagnosticArguments2 \
         >> ${outputFile2}

     $vtkdiagnostic --input ${dumpname}_${dumpnumber}_${partition}.vtu \
            $diagnosticArguments3 \
         >> ${outputFile3}

        done
    done
````

## Using Plotter to generate time series

I've written these scripts in Perl as it's very clever at extracting the data from the plotter output in the 'processing' script. But it would be easy to convert the 'plotting' ones into shell script.

### A sample script for running plotter on serial results

````
#!/usr/bin/perl
#system "setenv DISPLAY"

$path = "/misc/xerxes/users/lucy/fluidity/data/resolution--DIR/";
$filename = "low-res-dummy";
$scriptname = "rubscipt-diagnostics-background";

open (OUTPUT, ">raw-data");
print OUTPUT "\n\nthese results are for $filename using $scriptname\n\n";
close(OUTPUT);
  
$file = "$path$filename";
$script ="$path$scriptname";

$d = 1; 
$dumpname = "$file.d.$d.gz" ; 
while(open (INPUT, "$dumpname")){ 
    close (INPUT);

    print"$d\n";

    system ("cd $path");
    system ("rm $file.d");
    system ("cp $file.d.$d.gz $file.d.gz"); # || die"failed to copy ";
    system ("gunzip $file.d.gz"); # || die"failed to unzip";

    open (OUTPUT, ">infile");
    print OUTPUT "$file\n1\n1\n5\n1\n0\n";
    close(OUTPUT);

    system ("rm -rf mesh.001.all"); # || die"failed to rm mesh.001.all";
    system ("drawqt >> raw-data < infile ");
    system ("newplot -all mesh.001.all -script < $script >> raw-data > dev/null");
   
    $d =$d+1;
    $dumpname = "$file.d.$d.gz" ;
````

### A sample script for running plotter on parallel results

````
#!/usr/bin/perl

$path = "/tmp/lucy/PARALLEL/";

$filename = "ref-small-HYDROS-minus1-C";

$file = "$path$filename";

$scriptname = "rubscipt-parallel";
$script ="$path$scriptname";

$raw_data = "ref-small-HYDROS-minus1-C-data";

open (OUTPUT, ">$raw_data");
print OUTPUT "\n\nthese results are for $filename using $scriptname\n\n";
close(OUTPUT);

$d =1; 

# system ("gunzip $file.d?.$d.gz"); # || die"failed to unzip";
#$dumpname = "$filename.d1.$d.gz" ; 
$dumpname = "$filename.d1.$d" ; 

while(open (INPUT, "$dumpname")){ 
    close (INPUT);
   
#   system ("gunzip $file.d?.$d.gz"); # || die"failed to unzip";
    system(" fl2vtu $filename $d");
    system ("/misc/xerxes/users/lucy/fluidity/bin/mergevtu $filename\_$d");
    system ("newplot -vtk output.vtu -script < $script >> $raw_data");

    print"\n\n\n$d\n\n\n";
    print OUTPUT "\n\nthese results are for $filename dump $d\n\n";

    $d =$d+1;

    $dumpname = "$file.d1.$d" ; 	

#   print"\n$d\n";

### A sample script for processing the data

````
#!/usr/bin/perl

#next we need to create a file in which to put the diagnosed reults...

#$raw_data = "ref-small-HYDROS-minus1-D-data";
$raw_data = "ref-small-HYDROS-minus1-C-data";
$filename = "para-ref-C";

open (INPUT, "$raw_data")  || die("Could not open file!");
open (OUTPUT1, ">$filename-w_T-proc");
open (OUTPUT2, ">$filename-dT_dz-proc");
open (OUTPUT3, ">$filename-vort-proc");
open (OUTPUT4, ">$filename-EKE-proc");
open (OUTPUT5, ">$filename-plumes-proc");

#extract first line
while($line = <INPUT>) {


if($line =~ m/field          17 :/)
    {
        $line =$';
        $line =~ m/\( average/;
        $line =$`;
        print OUTPUT1 "$line \n";
    }

if($line =~ m/field          15 :/)
    {
        $line =$';
        $line =~ m/\( average/;
        $line =$`;
        print OUTPUT2 "$line \n";
    }

if($line =~ m/field          13 :/)
    {
        $line =$';
        $line =~ m/\( average/;
        $line =$`;
        print OUTPUT3 "$line \n";
    }

if($line =~ m/field           9 :/)
    {
        $line =$';
        $line =~ m/\( average/;
        $line =$`;
        print OUTPUT4 "$line \n";
    }

if($line =~ m/field          16 :/)
    {
        $line =$';
        $line =~ m/\( average/;
        $line =$`;
        print OUTPUT5 "$line \n";
    }
}
````
This produces text files that are just columns of numbers then plotting them to look like hovmoller plots:

### A sample script for plotting the data

% LOAD RESULTS 

cd /misc/xerxes/users/lucy/analysis/DATA2/

FILE = input('what is the filename?    ','s')

INPUT_EKE    = load(strcat (FILE, '-EKE-proc'));
INPUT_vort    = load(strcat (FILE, '-vort-proc'));
INPUT_dT_dz    = load(strcat (FILE, '-dT_dz-proc'));
INPUT_w_T    = load(strcat (FILE, '-w_T-proc'));
INPUT_plumes    = load(strcat (FILE, '-plumes-proc'));

% make the data all the same size 

data_size=(48*20);
%data_size=length(INPUT_EKE);

data_length=(data_size/20);
data_length=data_length(1);

% constants...
low_Kv=0.1; med_Kv=0.2; high_Kv=0.4;

% CALCULATE 

OUTPUT_EKE=INPUT_EKE(1:data_size)';
OUTPUT_vort=(INPUT_vort(1:data_size).^(0.5))';
OUTPUT_HF=(INPUT_w_T(1:data_size)+(med_Kv*INPUT_dT_dz(1:data_size)))';
OUTPUT_plumes=INPUT_plumes(1:data_size)';

%reshaping... 

OUTPUT_vort=reshape(OUTPUT_vort, 20, data_length);
OUTPUT_EKE=reshape(OUTPUT_EKE, 20, data_length);
OUTPUT_HF=reshape(OUTPUT_HF, 20, data_length);
OUTPUT_plumes=reshape(OUTPUT_plumes, 20, data_length)/(2E8);

depth1=[1:20]';
depth_fixed_mesh=repmat(depth1,1,data_length);
depth_fixed_mesh=depth_fixed_mesh*100;

clear time_fixed_mesh;
time1=(1:1:(data_length));
for i = 1:20
time_fixed_mesh(i,:)=time1(1,:);
end
clear i; clear time1;

%plotting... 

figure;pcolor(time_fixed_mesh,depth_fixed_mesh,(OUTPUT_HF)); shading flat; caxis([-3E5 0]); colorbar; 
figure;pcolor(time_fixed_mesh,depth_fixed_mesh,log10(OUTPUT_EKE)); shading flat; caxis([2 7]); colorbar;
figure;pcolor(time_fixed_mesh,depth_fixed_mesh,log10(OUTPUT_vort)); shading flat; caxis([-2 1]); colorbar;
figure;pcolor(time_fixed_mesh,depth_fixed_mesh,(OUTPUT_plumes)); shading flat; caxis([0 3]); colorbar;
````

### Extracting the data to manipulate in Matlab

If you just want to open the raw data in Matlab, Matthew has a version of drawqt that can be used with this script:

    /misc/xerxes/users/lucy/fluidity/bin/drawqt-MATLAB 

````
#!/usr/bin/perl

$path = "/misc/xerxes/users/lucy/fluidity/data/Validation--DIR/";
$filename = "highres-VelSens3-dT300";
$filename = "single-cool-dummy";

$file = "$path$filename";

$d = 71; 

$dumpname = "$filename.d.$d.gz" ; 
 while(open (INPUT, "$dumpname")){ 
	close (INPUT);


   system ("rm $file.d");
	system ("cp $file.d.$d.gz $file.d.gz"); # || die"failed to copy ";
	system ("gunzip $file.d.gz"); # || die"failed to unzip";
   
	open (OUTPUT, ">infile");
	print OUTPUT "$file\n1\n1\n8\n";
	close(OUTPUT);

 #think this only works on enigma etec? older machines...
 
 	system ("  /misc/xerxes/users/lucy/fluidity/bin/drawqt-MDP-140704 > /dev/null < infile ");
	system("rename Results.dat Results_$d Results.dat");
  
	print"$d\n";
   print OUTPUT "\n\nthese results are for $filename dump $d\n\n";

	$d =$d+1;
	$dumpname = "$file.d.$d.gz" ;
 }
[edit] Making movies in Matlab
and then plot this data to look for water masses?..
 %clear 
 cd /misc/xerxes/users/lucy/fluidity/data/Validation--DIR
 FILE=input('what is the filename?	','s')

 for i = 1:96

 I=num2str(i);
 %load(strcat (FILE, '_', I));

 Results = (strcat (FILE, '_', I));

 test=(eval(Results));

 figure(1); plot(test(:,6), test(:,7),'red x'); axis([-0.2 0.2 -0.1 0.02]);
         Movie1(:,i) = getframe;
         
 % figure(2); plot(test(:,4), test(:,5),'red .'); axis([-0.6 0.6 -0.6 0.6]);
 %         Movie2(:,i) = getframe;
         
 %figure(3); plot(test(:,7), test(:,3),'red x'); axis([-0.1 0.02 -2000 0]);
 %         Movie3(:,i) = getframe;
         
 end
      movie(Movie1)
 %      movie(Movie2)
 %      movie(Movie3)
[edit] If you want to know how the number of nodes is changing
extract the head of the *.d file...
 #!/usr/bin/perl

 $path = "/misc/xerxes/users/lucy/fluidity/data/Validation--DIR/";

 $filename = "highres-VelSens3-dT300";

 $raw_data = "highres-Velsens3-data";

 open (OUTPUT, ">$raw_data");
 print OUTPUT "\n\nthese results are for $filename using $scriptname\n\n";
 close(OUTPUT);
  
 $file = "$path$filename";
 $script ="$path$scriptname";

 $d = 1; 
 $dumpname = "$filename.d.$d.gz" ; 
 while(open (INPUT, "$dumpname")){ 
	close (INPUT);

   system ("rm $file.d");
	system ("cp $file.d.$d.gz $file.d.gz"); # || die"failed to copy ";
	system ("gunzip $file.d.gz"); # || die"failed to unzip";
   
	open (OUTPUT, ">infile");
	print OUTPUT "$file\n1\n1\n5\n1\n0\n";
	close(OUTPUT);

	system ("head $file.d  >> $raw_data < infile ");

	print"$d\n";
   print OUTPUT "\n\nthese results are for $filename dump $d\n\n";

	$d =$d+1;
	$dumpname = "$file.d.$d.gz" ;
 }
[edit] and extract the number of nodes
 #!/usr/bin/perl

 $raw_data = "highres-Velsens3-data";

 open (INPUT, "$raw_data")  || die("Could not open file!");
 open (OUTPUT1, ">$raw_data-w_T-nodes");

 #extract first line
 while($line = <INPUT>) {

 if($line =~ m/   18 /)
 {
 $line =$';
 $line =~ m/ 0        0/;
 $line =$`;
 print OUTPUT1 "$line \n";
 }
 }
 close (INPUT);
 close (OUTPUT1);
[edit] To extract number of nodes and elements on multiple .d dumps and output in an ordered list on standard output
Invoke the script in the directory containing all the dumps with:
nodecount filename
It will produce a dump to the standard output - one line per file, sorted in the order the files were dumped. Each line has three columns: number of dump, number of nodes and number of elements.
Note the filename can be any of the dump files in the directory (or just the stem, without .d.1 etc.) If you have any problems, please contact me - adam
The script below is named 'nodecount':
 #!/usr/bin/perl
 # nodecount filename
 # written by adam candy on 040831

 sub sortdumps {
	$atemp = $a; $btemp = $b;
	$atemp =~ s/$dumpstemdot//;
	$btemp =~ s/$dumpstemdot//;
	$atemp <=> $btemp;
 };

 if ($#ARGV == -1) {print "usage: nodecount dumpfilestem\n"; exit 0;};
 @temp = split (/\./, $ARGV[0]);
 $dumpstem = $temp[0];
 $dumpstemdot = $dumpstem.".d.";

 $dirtoread="./";
 opendir(curdir, $dirtoread) || die "Error: Cannot read current directory!";
 @files= readdir(curdir);
 closedir(curdir);

 for ($counter = $#files; $counter >= 0; $counter --)
 {
	$element = shift(@files);
 #	print $counter," ",$dumpstemdot," ",$element,": ",index($element,$dumpstemdot),"\n";
	if ((index($element,$dumpstem.".d.")) == 0) {push(@files, $element);};
 };

 if ($#files == -1) {print "Error: Cannot find any dumps for $dumpstem.\n"; exit 0;};
 @files = sort sortdumps (@files);

 print "Number of nodes and elements for dumps: ",$dumpstem,"\n";
 $outputfilename=$dumpstem.".nodecount";

 open (outputfile, ">$outputfilename") || die "Error: Cannot create outputfile!";
 foreach $f (@files)
 {
	open (dumpfile, "$f") || die "Error: Cannot open file $f";
	$line = <dumpfile>;
	$line = <dumpfile>;
	$line =~ tr / //s;
	@linedata = split (/ /,$line);
	if ($#linedata < 4)
	{print "Error: File $f is the wrong format!  Excluding from output.\n";}
	else {
	$dumpnumber = $f; $dumpnumber =~ s/$dumpstemdot//;
	print (outputfile "$dumpnumber $linedata[1] $linedata[2]\n");
	print             "$dumpnumber $linedata[1] $linedata[2]\n";
	};
	close (dumpfile) || die "Error: Cannot close file $f";
 }
 close (outputfile) || die "Error: Cannot close output file!";
[edit] Plotting the .s data file with Matlab (what you can do with flgraph and xmgr)
The following .m file should do the trick. At the moment you need to delete the comments preceded by @ at the head of the file. Read_DotS_file.m:
clf; clear; format long;
file = input('File name please:   ','s');
fid = fopen(file);
A = fscanf(fid,'%13E');
N = input('How many columns are there in the .s file?:   ');
AA = reshape(A',N,size(A,1)/N)';
fprintf(1,'Now enter the two columns you would like to plot e.g. for speed against time enter 1 (ENTER) and then 6.\n');
C1 = input('First column:  ');
C2 = input('Second column:  ');
plot(AA(:,C1),AA(:,C2))
[edit] The flintegrate Tool

[edit] What is flintegrate?
The flintegrate tool was written by Geoff Bell and Dave Munday. It is designed to divide a model domain into a number of "classes". Each class is the section of the domain contained between two iso-surfaces of a selected field, with the number of classes, and iso-surface values, determined by the user at run time. Flintegrate calculates the volume contained within a class and then volume integrates over them.
[edit] Using flintegrate
The flintegrate tool is compiled by default when you make fltools, which deposits an flintegrate exectuable in the relevant bin directory. You then run flintegrate using:
/path/to/fluidity/flintegrate project_name dump_no vol_tracer_name int_tracer_name
In order to run successfully, flintegrate must find two files in the current directory. A vtu file called project_name_dump_no.vtu (i.e. named in the way that fl2vtu does) and a ClassData file.
Both vol_tracer_name and int_tracer_name should be vtu field names, such as those given in project_name.fld. If you wish to use a velocity field as one of the specified fields, simply use Velocity1-3 (for u, v, w, respectively). The field given by vol_tracer_name is used to define the classes within the model domain, whilst int_tracer_name is the field that will be volume integrated. These need not be different fields, but both must be given at run time.
ClassData contains the information that flintegrate requires to divide the domain into classes. The first line of the file should be an integer number of classes. The remaining lines should contain no_classes+1 monotonically increasing real threshold values. Flintegrate uses these threshold values to determine the iso-surfaces of vol_tracer by which it chops up your domain.
[edit] What does flintegrate output?
The result of running flintegrate is a single output file called project_name_dump_name.flint, which contains the following columns:
"Class" - the class number
"T0 Threshold" - the tracer value at the "bottom" of the class.
"Partial Vol." - the volume of the domain "above" the tracer value given by "T0 Threshold"
"Class Vol." - the volume of the domain contained between subsequent "T0 Threshold" values.
"Partial Int." - the integrated value of the int_tracer field "above" the classes value of "T0 Threshold"
"Class Int." - the integrated value of the int_tracer field between subsequent "T0 Threshold" values.
The screen dump reports the results of a few sanity checks. Firstly, that the sum of the volume classes is equal to the total volume of the domain. Secondly, that the number of subroutine calls is equal to the number you'd expect (number of elements x number of classes).
[edit] How Does flintegrate Work?
The flintegrate tool takes your threshold values and works out how much of each element is contained "above" that threshold (where "above" indicates that the value of the given field is greater than the threshold given, rather than physically higher). It then finds out the volume between two thresholds by differencing these two values. There are only five cases that flintegrate needs to consider:
An entire element is above the current threshold.
Three nodes of an element are above the current threshold.
Two nodes of an element are above the current threshold.
Only one node of an element is above the current threshold.
No node of an element is above the current threshold.
The relevant volumes are found by applying
Volume = \frac{1}{6}\begin{vmatrix}{\mathbf a}-{\mathbf b}\\{\mathbf a}-{\mathbf c}\\{\mathbf a}-{\mathbf d}\end{vmatrix},
where a, b, c, d are the position vectors of a tetrahedron's vertices.
In case (1), the relevant positions vectors are simply the coordinates of the element's nodes. In case (2), the volume of the excluded tetradhedron is subtracted from the entire volume of the element. For case (3), the included section of the element is divided into three sub-tetrahedra, whose volume is calculated as above. When only one node is included, case (4), the problem is essentially the same as case (1), but the edge vectors (a-b, etc) are shorter. Case (5) is so trival its barely worth mentioning!
The integration of the basis functions is carried out using the generalisation of the above to four dimensions, in which the fourth "position" is the value of the basis function at that physical point. Care is required to ensure that all of the hyper-volume is included, especially in case (2), when all four basis functions will have non-zero values at the points were the iso-surface of vol_tracer slices through the element.
[edit] Example
The gem file located here Local:Flintegrate Example creates a 2x2x2 cube where a number of fields have been defined with simple linear gradients, given by
Temperature = 1 + z,
tracer = 1 + x,
u = x,
v = y,
w = z.
These distributions can be used to test flintegrates output. For example, try running flintegrate linear-cube 1 Velocity3 Temperature, with ClassData given by
10
-1.0
-0.8
-0.6
-0.4
-0.2
0.0
0.2
0.4
0.6
0.8
1.0
This will partition the domain into 10 chunks, each extending 0.2 units along the vertical axis and taking up the entire horizontal extent of the cube. The volume of all 10 classes should be 0.8 units , and the volume integral of the Temperature field should look like
\int_{-1}^{1}\mathrm{d}x\int_{-1}^{1}\mathrm{d}y\int_{z_1}^{z_2} 1+z \;\mathrm{d}z = 4\left( z_2 - z_1 \right) + 2\left( z_2^2 - z_1^2\right) ,
where z1 is the vertical coordinate that defines the bottom of the class and z2 is the vertical coordinate that defines the top of the class. For the ClassData given, this should produce an linear-cube_1.flint containing:
@
@(1):CLASS          (2):T0 THRESHOLD    (3):PARTIAL VOL.    (4):CLASS VOL.      (5):PARTIAL INT.    
@(6):CLASS INT .    
@@6
 0.100000E+01-0.100000E+01 0.800000E+01 0.800000E+00 0.800000E+01 0.800000E-01
 0.200000E+01-0.800000E+00 0.720000E+01 0.800000E+00 0.792000E+01 0.240000E+00
 0.300000E+01-0.600000E+00 0.640000E+01 0.800000E+00 0.768000E+01 0.400000E+00
 0.400000E+01-0.400000E+00 0.560000E+01 0.800000E+00 0.728000E+01 0.560000E+00
 0.500000E+01-0.200000E+00 0.480000E+01 0.800000E+00 0.672000E+01 0.720000E+00
 0.600000E+01 0.000000E+00 0.400000E+01 0.800000E+00 0.600000E+01 0.880000E+00
 0.700000E+01 0.200000E+00 0.320000E+01 0.800000E+00 0.512000E+01 0.104000E+01
 0.800000E+01 0.400000E+00 0.240000E+01 0.800000E+00 0.408000E+01 0.120000E+01
 0.900000E+01 0.600000E+00 0.160000E+01 0.800000E+00 0.288000E+01 0.136000E+01
 0.100000E+02 0.800000E+00 0.800000E+00 0.800000E+00 0.152000E+01 0.152000E+01
The above example is also used as the basis for the flintegrate test case, which can be found in tests/flint-test. This test confirms that flintegrate is both calculating the volumes of the classes correctly, and also volume integrating the Temperature field over the classes.