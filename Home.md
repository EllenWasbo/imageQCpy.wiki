<!-- WIKIDOC CONFIG
--filename imageQCpy_user_manual.pdf
--page-size A4
--margin-top 2cm
--margin-left 2cm
--margin-bottom 2cm
--margin-right 2cm
--footer-font-name Verdana
--footer-font-size 9
--footer-spacing 10
--footer-right [page]
--javascript-delay 2000
WIKIDOC CONFIG -->

<!-- WIKIDOC HTMLHEAD
<html>
<head>
<STYLE type='text/css'>
	html { font-family: Verdana, Geneva, sans-serif; font-size: 20px; }
	.covertitle { padding-top: 40%; text-align: right; font-size: 40px; }
	.generated { font-size: 12px; }

	table { border-collapse: collapse;  margin: 1em auto 1em auto; width: 90%;}	
	table { border: 1px solid #ccc; }

	tr td:first-child { border-right: 1px solid #ccc; }
	tr.topborder td { border-top: 1px solid #ccc; }
	table td { font-family: Verdana,Geneva,sans-serif; font-size: 15pt; vertical-align: top; padding: 5px; }

	h1 { page-break-before: always; font-size: 30px; }
	h2 { margin-top: 3ex; font-size: 24px; }
	h3 { margin-top: 3ex; font-size: 20px}

	span.inline {display: inline;}

	table.datafifo td, table.combinedtime td { border:1px solid grey; text-align: center;}
	table.datafifo td:first-child { text-align: left; }
	table.datafifo tr:first-child td { font-weight: bold; }

	.green {background-color: #73e600;}
	.yellow {background-color: yellow;}
	.breakbefore { page-break-before: always; }
	.breakafter { page-break-after: always; }
	.wiki_only { display: none; }

	img { padding: 5px; }
	img.bram_recorder { width:30%; padding: 10px; }
	img.simple_tdc { width:82%; }
	img.doublepage_TDC { width:82%; }
	img.TDL { width:70%; }
	img.jTDC { width:82%; }
	img.serializer { width:80%; padding: 20px 0 20px 0; }
	img.readout_inl { width:62%; padding: 0; }
	img.readout_dnl { width:62%; padding: 0; }
	img.lab { padding:0; }
</STYLE>
<script type="text/x-mathjax-config"> 
    MathJax.Hub.Config({ 
        "HTML-CSS": { scale: 200, linebreaks: { automatic: false } }, 
        SVG: { linebreaks: { automatic:false } } 
        });
</script>
<script type="text/javascript"
  src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML">
</script>
</head>
<body>
WIKIDOC HTMLHEAD -->

<!-- WIKIDOC HTMLFOOT
</body></html>
WIKIDOC HTMLFOOT -->

<!-- WIKIDOC COVER
<div class='covertitle'><b>imageQCpy</b> User Manual<br><span class='generated'>generated from imageQCpy github wiki: ###_WIKIDOC_GENDATE_###</span></div>
<div><img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/iQC_icon256.png?raw=true" align=right width="256"></div>
WIKIDOC COVER -->

<!-- WIKIDOC TOCXSL
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="2.0"
                xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
                xmlns:outline="http://wkhtmltopdf.org/outline"
                xmlns="http://www.w3.org/1999/xhtml">
  <xsl:output doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
              doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"
              indent="yes" />
  <xsl:template match="outline:outline">
    <html>
      <head>
        <title>Contents</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <style>
          h1 {
            text-align: left;
            font-size: 26.6px;
            font-family: verdana;
          }
          div {border-bottom: 1px dashed rgb(200,200,200);}
          span {float: right;}
          li {list-style: none;}
          ul {
            font-size: 13px;
            font-family: verdana;
          }
          ul ul {font-size: 85%; }
          ul {padding-left: 0em; }
          ul ul {padding-left: 1em;}
          a {text-decoration:none; color: black;}
          ul.toplevel li { margin-bottom: 1em;  }
          ul.sublevels li { margin-bottom: 0em;  }
          ul li:last-child { margin-bottom: 1em; }
        </style>
      </head>
      <body>
        <h1>Contents</h1>
        <ul class="toplevel"><xsl:apply-templates select="outline:item/outline:item"/></ul>
      </body>
    </html>
  </xsl:template>
  <xsl:template match="outline:item">
     <li>
      <xsl:if test="(@title!='') and (@title!='Contents')">
        <div>
          <a>
            <xsl:if test="@link">
              <xsl:attribute name="href"><xsl:value-of select="@link"/></xsl:attribute>
            </xsl:if>
            <xsl:if test="@backLink">
              <xsl:attribute name="name"><xsl:value-of select="@backLink"/></xsl:attribute>
            </xsl:if>
            <xsl:value-of select="@title" /> 
          </a>
          <span> <xsl:value-of select="@page" /> </span>
        </div>
      </xsl:if>
      <ul class="sublevels">
        <xsl:comment>added to prevent self-closing tags in QtXmlPatterns</xsl:comment>
        <xsl:apply-templates select="outline:item"/>
      </ul>
    </li>
  </xsl:template>
</xsl:stylesheet>
WIKIDOC TOCXSL -->

<!-- end of config section -->

<!-- WIKIDOC PDFONLY
<h1>Preface</h1>
WIKIDOC PDFONLY -->


<img src="https://github.com/EllenWasbo/wiki_images/blob/main/imageQC/icons/iQC_icon128.png" height="128px" />  ImageQC<br>
 - a medical physics tool for working with DICOM images and other information from medical imaging devices.

Get notified on new versions by sending me an e-mail (ellen.wasbo(-the-curly-a-)sus.no and I'll put you on the notify-list.

The ambitions for imageQC
* Implement a wide range of image quality tests with flexible test parameters for CT, X-ray, mammography, MR and nuclear medicine (planar, SPECT, PET)
* Provide flexible visualization options to facilitate troubleshooting
* Offer options for saving test and output settings to automate repetitive tasks, either fully or semi automated with possibilities for manual input
* Provide tools for handling DICOM-related issues
  * Rename DICOM files based on header content
  * Move and reorganize DICOM files into folders based on header content
  * Extract specified DICOM header data
* Offer options to simulate images and/or image artifacts to validate results against known inputs 
* Extract data from vendor QC reports (.pdf, .xml, .txt files)

[Download user manual as pdf](https://www.dropbox.com/s/sz62zje2wwepxd0/imageQCpy_user_manual.pdf?dl=0).

Demo videos are available on [youtube channel imageQC](https://www.youtube.com/@imageQC/playlists)

The software is licensed under the terms of [GPL v2](http://choosealicense.com/licenses/gpl-2.0/) which include the statement 'BECAUSE THE PROGRAM IS LICENSED FREE OF CHARGE, THERE IS NO WARRANTY FOR THE PROGRAM .... THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU'. In short, there is no warranty, however, I do my best to ensure the software works as intended and will continue to improve and maintain it for the foreseeable future.
