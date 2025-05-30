# Digital Epigraphy Workshop<br/>3D imaging and EpiDoc encoding
Trinity College Dublin and Maynooth University<br/>26-28th May 2025

Tutors: Gabriel Bodard, Megan Kasten, Patricia O’Connor, Nora White

Keynotes: Pádraic Moran, Charlotte Roueché

Link to full programme including times and venues: https://ahi.maynoothuniversity.ie/mind-material-middle-ages/wp-content/uploads/2025/03/Programme.pdf

* Programme short link: [tinyurl.com/MUEpiDoc](https://tinyurl.com/MUEpiDoc)

## Devices to bring on the day:
1. Laptop (especially for day 1, a tablet won’t be enough)
   1. For 3D, using a mouse will be much better than your trackpad
1. Digital camera. Feel free to bring a good camera if you have one, but a tablet or smartphone will also be just fine
   1. Including a physical cable to transfer photographs to your laptop
   1. If you use an iPhone/iPad as your camera, make sure you know how to [download images as JPG files](https://www.howtogeek.com/345504/how-to-open-heic-files-on-windows-or-convert-them-to-jpeg/)

## Software to install in advance:
1. Oxygen XML Editor ([download](https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html)) ([30-day free trial](https://www.oxygenxml.com/xml_editor/register.html?p=editor))
   1. If you prefer, you may instead use an open source XML editor such as [Visual Studio Code](https://code.visualstudio.com/download), with the extensions **XML (XML Language Support by Red Hat)** and **tei-publisher-vscode (Visual Studio Code extension to support TEI editing)** installed. You may need to restart your computer after installing plugins.
   1. For the EpiDoc exercises: download the [EpiDoc Template](https://epidoc.stoa.org/gl/latest/ex-epidoctemplate.xml?format=raw) (right-click on the link and "save link as…") 
1. Agisoft Metashape Pro ([download](https://www.agisoft.com/downloads/installer/)) (activate 30-day free trial [<u>not demo</u>] on installation)
1. Relight ([download](https://github.com/cnr-isti-vclab/relight/releases)) ([instructions](https://github.com/cnr-isti-vclab/relight/wiki))
   1. Note that your computer may not recognise the software—the installation instructions from the above link provide guidance on how to bypass these warnings.

## Watch tutorial videos in advance.

### Before Monday:

(1) Photogrammetry:
* [Theory of photogrammetry](https://youtu.be/FomQoU6wDwE) (12 min) ([slides](https://docs.google.com/presentation/d/1CrU3weHWAnBRJ3zHIKSCRR24jzjB4nPYPwKSlVmRaLE/present)) (Alicia Walsh) 
* [Photography for photogrammetry](https://youtu.be/E31SS_mB1X8) (3 min) (Alicia Walsh)  
* [Walkthrough of photogrammetry with Metashape](https://youtu.be/G-il2Neh928) (11 min) (Alicia Walsh)
* [Overview of Metashape interface](https://youtu.be/onPOBaS5fCA) (5 min) (Alicia Walsh) 

Optional: you may like to watch some of these further instructional videos before the workshop:
* [3D approaches and methods](https://youtu.be/pSJ11xjSbw4) (10 min) ([slides](https://docs.google.com/presentation/d/1gNUGx7iHSRtskTeYZ1QafxnKditchvMUU6VkdhFMT2Q/present)) (Gabriel Bodard)  
* [Types of 3D scanning and imaging](https://youtu.be/S19IxyCDOQ8) (10 min) ([slides](https://docs.google.com/presentation/d/1Ca1Yaqdgl-dN6zT8Gs6UWq7pzPMEdKp4Z5o4BJ11Cvg/present)) (Alicia Walsh) 
* [Types of 3D object](https://youtu.be/_i_dxiDnWNU) (20 min) ([slides](https://docs.google.com/presentation/d/1c9bzs3khI2ORxMHuBxKeu8XdWfDLhmbGkH3SSH4tD9c/present)) (Gabriel Bodard)  
* [Photogrammetry software options](https://youtu.be/yWQ306iscD8) (14 min) ([slides](https://docs.google.com/presentation/d/1T6xsxp9-4Oxx7PRx2nGvxopQ6twEMx2c7uhu9cu4P-E/present)) (Gabriel Bodard) 
* [Introduction to outdoor photogrammetry](https://youtu.be/itSrx8HOUgI) (10 min) ([slides](https://docs.google.com/presentation/d/1fQBgX64GwZ035BwBxytvHRwMZu-H0Dww3uKr0nxzTM0/present)) (Alicia Walsh)
* [Outdoor photogrammetry field demo](https://youtu.be/EKcnPNSStNA) (3 min) (Valeria Vitale & Gabriel Bodard)

We won’t have time to work on this, but if you have an object you need to image in two parts, may be useful:
* [Aligning and merging chunks](https://youtu.be/WjzQ25j7OHA) (12 min) (Alicia Walsh)

(2) Reflectance Transformation Imaging:
* [Intro to RTI photography/capture](https://youtu.be/ZfSWWfMqIQM?si=SGAMy5-sdbq9TFv-) (17 min) (#dariah Teach/Costas Papadopoulos)
* [Intro to RTI photography/capture of large objects/monuments](https://youtu.be/54fBoftqqwo) (16 min) (Megan Kasten)
* [Processing RTI/PTM in Relight](https://youtu.be/ZrInSYLtHzA) (12 min) (Megan Kasten)

### Before Tuesday:
For both exercises:
* Download the [EpiDoc Template](https://epidoc.stoa.org/gl/latest/ex-epidoctemplate.xml?format=raw) (right-click and "save link as…") 
* Also available at the following link [EpiDoc Template](https://raw.githubusercontent.com/EpiDoc/Source/main/guidelines/xml/ex-epidoctemplate.xml) (right-click and select "save page as")
* [Donaghmore Stone](https://exist-db.euganeus.arts.gla.ac.uk/exist/apps/ogham/pages/detail.html?doc=I-KID-008)

(1) Object Description:

Required: watch the following instructional videos (as needed) before the workshop:
* [The Rules of XML](https://youtu.be/qS5ZdfwMfIA) ([slides](https://tinyurl.com/xmlrules)) (Gabriel Bodard) (19 min)  
* [Introduction to EpiDoc Guidelines](https://youtu.be/mK8S-olT34k) (Irene Vagionakis) (13 min)  
* [Introduction to Oxygen XML Editor](https://youtu.be/JqnhTCpeIOg) (Gabriel Bodard) (19 min)  
* [Structure QuickReference](https://youtu.be/hk8RyH7tBY4) ([PDF](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/msword/structure-cheatsheet.pdf?format=raw)) (Irene Vagionakis) (5 min)  
* [Description of Object](https://youtu.be/wbbRpSKa-ZY) ([slides](https://docs.google.com/presentation/d/1P63Uz6XgYMb1RZd-XIGkmcqiiRt639AxJNTEheqhn14/present)) (Irene Vagionakis) (9 min)  
* [Description of campus or layout](https://youtu.be/qUQwSLxC0jE) ([slides](https://docs.google.com/presentation/d/1HM5n2BTJSiEro_eilXlDxiW725FKtQTEc_Gp8LRBwtY/present)) (Gabriel Bodard) (5 min)  
* [Description of Hands, Lettering and Script](https://youtu.be/DEL4K0COJvM) ([slides](https://docs.google.com/presentation/d/1bR37tfFsS791rJ9T_FhtWMxsaeJLxCZi1xwOIs6Pa2s/present)) (Gabriel Bodard) (10 min)

Optional: you may also like to watch some of the following videos: 
* [Intro to XML](https://youtu.be/PbhSAua8M7I) ([slides](https://docs.google.com/presentation/d/1xWffXT_9gAUdVTsoqjOpkAB2YENUMaHLSptV1xinN7s/present)) (Elli Mylonas) (27 min) 
* [Edition metadata](https://youtu.be/mlk1buDWfgU) ([slides](https://docs.google.com/presentation/d/1oC6It_EUlITKul7v9prKn9NMhM5hrd8l__ZQbBwA4eA/present)) (Gabriel Bodard) (16 min) 
* [Repository and identifier](https://youtu.be/P2p5aiPnYA0) ([slides](https://docs.google.com/presentation/d/1MjUT2e9-s4FQYKjoo8zOswmMq_B94_tf4FwK8VPrgIE/present)) (Irene Vagionakis) (6 min)
* [Origin and locations of object](https://youtu.be/biQl8iqTtII) ([slides](https://docs.google.com/presentation/d/1yVye7sNb2lhoYbxvLcUlwxbCIPajg_MovR6ugPUCos0/present)) (Irene Vagionakis) (12 min)
* [Origin date](https://youtu.be/1617chQsYc8) ([slides](https://docs.google.com/presentation/d/1v2vS2t5b2zbDhjA9YQ9SPOGA6iEkDysTE-cv0_vjrhA/present)) (Gabriel Bodard) (18 min)

(2) Text transcription:

Required: watch the following instructional videos before the workshop:
* [Structure of an EpiDoc Edition](https://youtu.be/sjhB4cxc2wA) ([slides](https://docs.google.com/presentation/d/1CKUF9U3Gc_qWPZiRPLkfGfzlqh7C5u51pzESE6qdfzQ/edit)) (Irene Vagionakis) (18 min)  
* [EpiDoc Transcription Quick-Reference](https://youtu.be/TdugL3P_6VI) ([PDF](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/msword/quickref.pdf?format=raw)) (Gabriel Bodard) (10 min)  
* [Greek inscription example in Oxygen](https://youtu.be/X99YYZoZSl0) (Gabriel Bodard) (34 min)  
* [Abbreviations](https://youtu.be/Mi61GlWlbe0) ([slides](https://docs.google.com/presentation/d/1Pg_llzQT1heMs98EgMUT7w1uGY0RgwBgTbpKrVy4cJ8/present)) (Irene Vagionakis) (8 min)  
* [Symbols](https://youtu.be/dJFQ5deKquM) ([slides](https://docs.google.com/presentation/d/1vco4xkRb91YD705UmGxikIOMDuSRW61k0qLL21ubzPw/present)) (Irene Vagionakis) (10 min)  
* [Complex lacunae](https://youtu.be/5IldEHfFCeg) ([slides](http://tinyurl.com/gaplacuna)) (Gabriel Bodard) (14 min) 
 
Optional: you may also like to watch some of the following videos: 
* [Latin inscription example in Oxygen](https://youtu.be/JuR70GTBouc) (Irene Vagionakis) (17 min)  
* [Fragments and sections of text](https://youtu.be/UEKy6fENHGU) ([slides](http://bit.ly/2mkSXGZ)) (Gabriel Bodard) (19 min)  
* [Verse Inscriptions](https://youtu.be/PGOCJBOMi6Q) ([slides](http://tinyurl.com/verseepidoc)) (Gabriel Bodard) (13 min)  
* [Certainty and precision](https://youtu.be/XEXMlNGxx9M) ([slides](https://docs.google.com/presentation/d/1RUct4ecZd5aUPusHM6HKB-x9akZSJlZs0zG8-BWPS0c/present)) (Gabriel Bodard) (17 min) 

### Before Wednesday:

* [Donaghmore Stone](https://exist-db.euganeus.arts.gla.ac.uk/exist/apps/ogham/pages/detail.html?doc=I-KID-008)
* [Logainm gazetteer](https://www.logainm.ie/en/) (e.g. [Donaghmore](https://www.logainm.ie/en/25412))
* [Geonames](https://www.geonames.org/) (e.g. [Maynooth](https://www.geonames.org/2962668/maynooth.html))
* [Pleiades gazetteer](https://pleiades.stoa.org/) (e.g. [Hibernia](https://pleiades.stoa.org/places/20487))
* [Research Organisation Registry](https://ror.org/) (e.g. [NMI](https://ror.org/035t6ww14))
* [Wikidata](https://www.wikidata.org/) (e.g. [MU](https://www.wikidata.org/wiki/Q2601879))

(1) Place and person tagging:

Required: watch the following instructional videos before the workshop:  
* [Authority lists](https://youtu.be/zYJvxuy9J7M) ([slides](https://docs.google.com/presentation/d/1uub14Rw_EHv9sDxf_feFgGzRmlAVn-k_pTuBzYlRMxg/edit)) (Martina Filosa) (16 min)  
* [Places mentioned in text](https://youtu.be/B3deTFww3ig) ([slides](https://docs.google.com/presentation/d/1QjYA5bEE_hkb-A2Cs8STDs65tEBpH8g0d7ys1CQrNKQ/present)) (Irene Vagionakis) (5 min)  
* [Names and persons](https://youtu.be/UfVZcc1oFJ8) ([slides](https://docs.google.com/presentation/d/1jzL62tv_Xmjx-H8Bdd3ejB_woJQJcgd8xTEAXTohQlM/present)) (Gabriel Bodard) (15 min)  

Optional: you may also like to watch some of the following videos:  
* [Words and lemmatization](https://youtu.be/QF2L_hWqzJA) ([slides](https://docs.google.com/presentation/d/1mp1wyDAY4Tb_tEMbxwWKiVMxdg7N-O7D6TeJ1WhKJcQ/present)) (Gabriel Bodard) (18 min)  
* [Arbitrarily indexable features](https://youtu.be/e0aRiXe9cZg) ([slides](https://docs.google.com/presentation/d/1K3vbT_yCiLO7pAKdlm6Ss3WkomssZHOsmDa3879b-X0/present)) (Irene Vagionakis) (6 min)  
* [Indexing transcription features](https://youtu.be/srIle-gQiLw) ([slides](https://docs.google.com/presentation/d/194gabbxy5O4vwwpbnh1UlG2ZSJ9ZEsdU3nD0xWp_2U8/present)) (Irene Vagionakis) (5 min)

(2) Editorial correction and critical apparatus:

Required: watch the following instructional videos before the workshop: 
* [Editorial corrections](https://youtu.be/R7ftZCMobkE) ([slides](https://tinyurl.com/siccorr)) (Gabriel Bodard) (13 min)  
* [Apparatus Criticus](https://youtu.be/A7g9fuJad3c) ([slides](https://docs.google.com/presentation/d/1AKY2aymsVLdn7k7ahEC1IATfU_1CQu9zymCe1v_aw5g/present)) (Gabriel Bodard) (26 min)  
* [Bibliography](https://youtu.be/XHcyK2aWZCI) ([slides](https://docs.google.com/presentation/d/1Y9is7CNSLa3g8CFxwH2bkNYoy72A91dhddMdGofmV24/present)) (Gabriel Bodard) (16 min)

## Further resources

* [EpiDoc-Markup list](https://www.jiscmail.ac.uk/epidoc-markup)
* [EpiDoc Tutorials Youtube channel](https://www.youtube.com/@epidoctraining855)
* [EpiDoc workshops calendar](https://github.com/EpiDoc/Tutorials/wiki/Syllabi)
* [EpiDoc resources from Institute of Classical Studies](https://ics.sas.ac.uk/ics-digital/epidoc)
* [EpiDoc at Wikipedia](https://en.wikipedia.org/wiki/EpiDoc) (excellent bibliography)
* [EpiDoc projects from DigiClass Wiki](https://wiki.digitalclassicist.org/Category:EpiDoc)
* [London Digital Classicist seminar, June–July 2025](https://blog.stoa.org/archives/4332)
* [EFES](https://github.com/EpiDoc/EFES/) (publication platform)
* [iSicily Viewer](https://isicily.github.io/epidoc-viewer/)
