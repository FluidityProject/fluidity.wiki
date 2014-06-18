First install the beamer package if you haven't already:

````
 wajig install latex-beamer-amcg
````

## Add movies directly to a PDF using Beamer

First make your animation in any way you wish. I use the following method and commands to make a movie from a series of PNG files. First, work out the optimum bit rate:

````
 optimal_bitrate = 50 * 25 * width * height / 256
````

Where the 50 is somewhere between 40 and 60 and controls quality. Then, using the msmpeg4v2 codec, which will work on most systems, do two pass encoding using the following commands

````
 opt="vbitrate=2343750:mbd=2:keyint=132:vqblur=1.0:cmp=2:subcmp=2:dia=2:mv0:last_pred=3"

 mencoder -ovc lavc -lavcopts vcodec=msmpeg4v2:vpass=1:$opt -mf type=png:fps=10 -nosound -o /dev/null mf://output_\*.png
 mencoder -ovc lavc -lavcopts vcodec=msmpeg4v2:vpass=2:$opt -mf type=png:fps=10 -nosound -o output.avi mf://output_*.png
````

Now convert the movie to flash format using ffmpeg

````
 ffmpeg -qscale 9 -i input.avi output.swf
````

You could play around with -qscale to give good filesize vs quality or limit the filesize with -fs. -size will control the size of the output (and has handy presets such as 'vga')

You will now need the flashmovie package from CTAN (http://www.ctan.org/tex-archive/macros/latex/contrib/flashmovie/). Install this.

At the top of your latex file add:

````
 \RequirePackage{flashmovie}
````

Note this should be the first command added.

Within your beamer latex document add the following to add a movie on a slide:

````
 \begin{frame}
 \frametitle{Zoltan}
 \flashmovie[width=0.9\textwidth,heigth=0.9\textheight,auto=1]{bfs.swf}
 \end{frame}
````

Make the PDF as usual. It may need a few runs to get rid of warnings.

### Experiences

* The size of the movie in the slide doesn't appear to be controllable. 
* The PDF is very large and will not work well on slower computer
* This requires Adobe Reader X with 9.0 < X <= 9.4-1 otherwise it just will not work (I have tested up to 9.5-1). The page at http://www.abarry.org/likelytobeforgotten/ provided a good guide. The instructions are repreated here incase it ready is forgotten!

1. Uninstall acroread using apt-get (which isn’t likely to be the right version)

````
 sudo apt-get remove acroread
````

2. [Download version 9.4.1 of acroread|ftp://ftp.adobe.com/pub/adobe/reader/unix/9.x/9.4.1/enu/AdbeRdr9.4.1-1_i486linux_enu.bin] from Adobe (note that the i486 version will still work on 64-bit systems)

3. Mark the package executable:

````
 cd your-download-directory
 chmod +xx AdbeRdr9.4.1-1_i486linux_enu.bin
````

4. Install acroread:

````
 ./AdbeRdr9.4.1-1_i486linux_enu.bin
````

If you install it in the default location then run /opt/Adobe/Reader9/bin/acroread directly or just append it's path to your PATH.