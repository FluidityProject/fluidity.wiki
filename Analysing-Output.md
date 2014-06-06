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
