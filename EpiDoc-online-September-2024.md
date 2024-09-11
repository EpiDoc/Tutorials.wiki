# EpiDoc workshop (Online only)

**Institute of Classical Studies, London. September 9–12, 2024**
* Monday Sep 9, 15:00 BST
* Wednesday Sep 11, 15:00 BST
* Thursday Sep 12, 15:00 BST

**Tutors**: Gabriel Bodard, Marta Fogagnolo, Tamara Kalkhitashvili, Polina Yordanova

**Booking**: https://ics.sas.ac.uk/events/epidoc-training (now closed)

We invite applications for a three-day online only, flipped training workshop in the use of EpiDoc (http://epidoc.sf.net/), the de facto standard for encoding ancient epigraphic and papyrological editions in TEI XML for online publication and interchange. The workshop will introduce the encoding of ancient texts in XML, and sources of information and support on EpiDoc. No technical knowledge is required, but participants are expected to be familiar with the transcription conventions for inscriptions and papyri (Leiden System and similar) and either Greek, Latin or other ancient languages.

The workshop will involve asynchronous training materials and exercises, and three hours of real-time support and discussion via video call, on the Monday, Wednesday and Thursday.

## Instructions:
* Install the free 30-day demo of the [Oxygen XML Editor](https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html) on your computer.
  * You will need to request and activate the 30-day license to open the software. Best not to do this before you are ready to start working!
* Watch the required videos before the first session (and each session)
  * NB some are optional; others you may be able to get the gist from the slides if you prefer
* Download the [EpiDoc Template](https://github.com/EpiDoc/Source/raw/main/guidelines/xml/ex-epidoctemplate.xml) (right-click and “save as”) and save into a new folder. Make a copy of this file for every new EpiDoc file you create.
* Download the Quick-reference documents: ([Transcription](https://raw.githubusercontent.com/EpiDoc/Source/main/guidelines/msword/quickref.pdf)) and ([Structure](https://svn.code.sf.net/p/epidoc/code/trunk/guidelines/msword/structure-cheatsheet.pdf)) (right-click and “save as”)

We will not be covering publication or display of EpiDoc files in this workshop. If you want to, you may try out by yourself one of the following methods for viewing your EpiDoc files in a browser:
* [iSicily EpiDoc Viewer](https://isicily.github.io/epidoc-viewer/)
* [Oxygen Stylesheets Project](https://github.com/EpiDoc/Training-materials) (see “[Running EpiDoc Stylesheets](https://github.com/EpiDoc/Training-materials/raw/master/Quickrefs/Running_Epidoc_Stylesheets.pdf)” for instructions)
* [EFES](https://github.com/epidoc/EFES/) (see “Optional publication display tool” below)

## Exercise:
### Before Monday
Starting with a copy of the [EpiDoc Template](https://github.com/EpiDoc/Source/raw/main/guidelines/xml/ex-epidoctemplate.xml) for each new document, create EpiDoc files for 2–3 inscriptions, papyri, seals or other text-bearing objects of your choice. You may pick your own texts, or use some of the examples below. Focus in particular on the ancient text field (div type=”edition”) for now. Leave aside any complex features you don’t know how to handle, but make sure that all Leiden brackets ( ) [ ] < > etc. are replaced with EpiDoc tags.
* Latin inscriptions:[ EDH](https://edh-www.adw.uni-heidelberg.de/home/),[ EDR](http://www.edr-edr.it/). Suggestions:[ HD000063](https://edh-www.adw.uni-heidelberg.de/edh/inschrift/HD000063),[ HD000319](https://edh-www.adw.uni-heidelberg.de/edh/inschrift/HD000319),[ EDR000014](http://www.edr-edr.it/edr_programmi/res_complex_comune.php?id_nr=EDR000014),[ EDR000015](http://www.edr-edr.it/edr_programmi/res_complex_comune.php?do=book&id_nr=EDR000015).
* Greek inscriptions:[ PHI](https://inscriptions.packhum.org/),[ AIUK collections on AIO](https://www.atticinscriptions.com/browse/bysource/). Suggestions:[ PH2302](https://inscriptions.packhum.org/text/2302),[ PH334064](https://inscriptions.packhum.org/text/334064),[ AIUK 2 no. 5](https://www.atticinscriptions.com/inscription/AIUK2/5?text_type=greek),[ AIUK 2 no. 8](https://www.atticinscriptions.com/inscription/AIUK2/8?text_type=greek).
* Papyri:[ Papyri.info](http://papyri.info/). Suggestions:[ BGU 1.4](http://papyri.info/ddbdp/bgu;1;4),[ P.Oxy 5364](http://papyri.info/ddbdp/p.oxy;83;5364).

### Before Wednesday
Pick another 3–4 texts and focus on the "Manuscript Description" features of the edition. Encode as many of the features of object description, document history, and other metadata as you can find.
  * The EpiDoc[ Structure Quick Reference](https://svn.code.sf.net/p/epidoc/code/trunk/guidelines/msword/structure-cheatsheet.pdf) (PDF) will be a useful guide to encoding
  * For more detail, see EpiDoc Guidelines section on [Descriptive and Historical data](https://epidoc.stoa.org/gl/dev/app-allsupp.html)
  * If you want to see some examples of already marked-up inscriptions, you may visit[ IGCyr](https://igcyr.unibo.it/),[ IOSPE](https://iospe.kcl.ac.uk/) or[ CGRN](http://cgrn.ulg.ac.be/).

### Before Thursday
For this exercise it would be particularly useful to use 2–3 of your own texts, or those with which you are most familiar, but feel free to use the sample sites above to find new, complex texts to use. Mark them up as richly as possible. Look for interesting features that you don’t yet know how to encode, and make your best effort at figuring them out. Bring your questions along to the Thursday session so we can try to work them out together.

## Videos:
### Background (optional)
* [Origins, goals and contributions to EpiDoc](https://youtu.be/TwGS47RqGWs) ([slides](https://docs.google.com/presentation/d/1XFiIBgoFiyvcfQm6dDDqK5XS5S5IfSmMDgA3AI6IBbQ/present)) (Gabriel Bodard) (27 min)
* [Why Publish inscriptions with XML?](https://youtu.be/oaTJW2y0yU8) ([slides](https://docs.google.com/presentation/d/1GXEEqR089tbOFMdi0l3J4JmSfI2klrFJX1rea7nPU_0/present)) (Charlotte Tupman) (18 min)
* [Reminder of the Leiden System](https://youtu.be/ISigJoXhisc) ([slides](https://docs.google.com/presentation/d/1WZ9esp9S1rKVfWQyZ-HuQTadN_NxMiW2XYi6yYTihtw/present)) (Irene Vagionakis) (20 min)
* [Introduction to EpiDoc Guidelines](https://youtu.be/mK8S-olT34k) ([guidelines](https://epidoc.stoa.org/gl/latest/)) (Irene Vagionakis) (13 min)
* [EpiDoc Transcription Quick-Reference](https://youtu.be/TdugL3P_6VI) ([QuickRef](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/msword/quickref.pdf?format=raw)) (Gabriel Bodard) (10 min)
* [Structure QuickReference](https://youtu.be/hk8RyH7tBY4) ([PDF](https://sourceforge.net/p/epidoc/code/HEAD/tree/trunk/guidelines/msword/structure-cheatsheet.pdf?format=raw)) (Irene Vagionakis) (5 min)

### Introductions—watch before Monday:
* [Semantic Markup example](https://youtu.be/1YHfRuqF6q8) ([slides](https://docs.google.com/presentation/d/1di8UJ0b8Iy1GFKI7vqKGLD6wgI9JwR3P0Irnfq1DEjc/present)) (Irene Vagionakis) (9 min)
* [The Rules of XML](https://youtu.be/qS5ZdfwMfIA) ([slides](https://tinyurl.com/xmlrules)) (Gabriel Bodard) (19 min)
* [Introduction to Oxygen XML Editor](https://youtu.be/JqnhTCpeIOg) (Gabriel Bodard) (19 min)
* [Structure of an EpiDoc Edition](https://youtu.be/sjhB4cxc2wA) ([slides](https://docs.google.com/presentation/d/1CKUF9U3Gc_qWPZiRPLkfGfzlqh7C5u51pzESE6qdfzQ/present)) (Irene Vagionakis) (18 min)
* [Abbreviations](https://youtu.be/Mi61GlWlbe0) ([slides](https://docs.google.com/presentation/d/1Pg_llzQT1heMs98EgMUT7w1uGY0RgwBgTbpKrVy4cJ8/present)) (Irene Vagionakis) (8 min)
* [Complex lacunae](https://youtu.be/5IldEHfFCeg) ([slides](http://tinyurl.com/gaplacuna)) (Gabriel Bodard) (14 min)
* [Optional] [Latin inscription example in Oxygen](https://youtu.be/JuR70GTBouc) (Irene Vagionakis) (17 min)
* [Optional] [Greek inscription example in Oxygen](https://youtu.be/X99YYZoZSl0) (Gabriel Bodard) (34 min)

### Further encoding details—watch before Wednesday
* [Symbols](https://youtu.be/dJFQ5deKquM) ([slides](https://docs.google.com/presentation/d/1vco4xkRb91YD705UmGxikIOMDuSRW61k0qLL21ubzPw/present)) (Irene Vagionakis) (10 min)
* [Fragments and sections of text](https://youtu.be/UEKy6fENHGU) ([slides](http://bit.ly/2mkSXGZ)) (Gabriel Bodard) (19 min)
* [Repository and identifier](https://youtu.be/P2p5aiPnYA0) ([slides](https://docs.google.com/presentation/d/1MjUT2e9-s4FQYKjoo8zOswmMq_B94_tf4FwK8VPrgIE/present)) (Irene Vagionakis) (6 min)
* [Description of Object](https://youtu.be/wbbRpSKa-ZY) ([slides](https://docs.google.com/presentation/d/1P63Uz6XgYMb1RZd-XIGkmcqiiRt639AxJNTEheqhn14/present)) (Irene Vagionakis) (9 min)
* [Description of campus or layout](https://youtu.be/qUQwSLxC0jE) ([slides](https://docs.google.com/presentation/d/1HM5n2BTJSiEro_eilXlDxiW725FKtQTEc_Gp8LRBwtY/present)) (Gabriel Bodard) (5 min)
* [Description of Hands, Lettering and Script](https://youtu.be/DEL4K0COJvM) ([slides](https://docs.google.com/presentation/d/1bR37tfFsS791rJ9T_FhtWMxsaeJLxCZi1xwOIs6Pa2s/present)) (Gabriel Bodard) (10 min)
* [Origin date](https://youtu.be/1617chQsYc8) ([slides](https://docs.google.com/presentation/d/1v2vS2t5b2zbDhjA9YQ9SPOGA6iEkDysTE-cv0_vjrhA/present)) (Gabriel Bodard) (18 min)
* [Origin and locations of object](https://youtu.be/biQl8iqTtII) ([slides](https://docs.google.com/presentation/d/1yVye7sNb2lhoYbxvLcUlwxbCIPajg_MovR6ugPUCos0/present)) (Irene Vagionakis) (12 min)

### Advanced EpiDoc—watch before Thursday
* [Edition metadata](https://youtu.be/mlk1buDWfgU) ([slides](https://docs.google.com/presentation/d/1oC6It_EUlITKul7v9prKn9NMhM5hrd8l__ZQbBwA4eA/present)) (Gabriel Bodard) (16 min)
* [Recording responsibility and revisions](https://youtu.be/aDLH-UN__o0) ([slides](https://docs.google.com/presentation/d/14BgslCamAGFuumySRIR05CGUBlBKg6x9nrFsS9yReTI/present)) (Polina Yordanova) (5 min)
* [Certainty and precision](https://youtu.be/XEXMlNGxx9M) ([slides](https://docs.google.com/presentation/d/1RUct4ecZd5aUPusHM6HKB-x9akZSJlZs0zG8-BWPS0c/present)) (Gabriel Bodard) (17 min)
* [Verse Inscriptions](https://youtu.be/PGOCJBOMi6Q) ([slides](http://tinyurl.com/verseepidoc)) (Gabriel Bodard) (13 min)
* [Names and persons](https://youtu.be/UfVZcc1oFJ8) ([slides](https://docs.google.com/presentation/d/1jzL62tv_Xmjx-H8Bdd3ejB_woJQJcgd8xTEAXTohQlM/present)) (Gabriel Bodard) (15 min)

### Optional advanced markup features
* [Editorial corrections](https://youtu.be/R7ftZCMobkE) ([slides](https://tinyurl.com/siccorr)) (Gabriel Bodard) (13 min)
* [Apparatus Criticus](https://youtu.be/A7g9fuJad3c) ([slides](https://docs.google.com/presentation/d/1AKY2aymsVLdn7k7ahEC1IATfU_1CQu9zymCe1v_aw5g/present)) (Gabriel Bodard) (26 min)
* [Bibliography](https://youtu.be/XHcyK2aWZCI) ([slides](https://docs.google.com/presentation/d/1Y9is7CNSLa3g8CFxwH2bkNYoy72A91dhddMdGofmV24/present)) (Gabriel Bodard) (16 min)

### Optional publication display tool:
* [Displaying EpiDoc files using EFES](https://youtu.be/zk4Pt3MdJpg) (Gabriel Bodard, Irene Vagionakis & Polina Yordanova) (18 min)
* EFES instructions and documentation at: https://github.com/EpiDoc/EFES/wiki/User-Guide

## Further Resources

### Oxygen not auto-completing or giving contextual menus
* With an EpiDoc file open, try pressing the "validate" button on the Oxygen toolbar. (The button with a red check mark.) 
![validate](https://github.com/user-attachments/assets/0934f498-b4b5-4d4c-9d12-5f750d06ab52)
* If a security message pops up (possibly complaining about an insecure, external schema file), it should give you the options "accept", "accept and remember" or "reject". Select "accept and remember".

* If this doesn't fix the issue, try downloading the schema (right click on [this link](https://epidoc.stoa.org/schema/latest/tei-epidoc.rng) and **Save as…**), and put it in the same folder on your computer as your XML files.
* Change the second and third lines of your XML file so they list only the file name, not the full URL. I.e. change `<?xml-model href="http://epidoc.stoa.org/schema/latest/tei-epidoc.rng"` to `<?xml-model href="tei-epidoc.rng"` — twice.

### Free alternatives to Oxygen
* Oxygen is an excellent XML editor, especially for TEI and EpiDoc, and good value for money. However if you want to work with a free tool, any "code editor" (such as [Atom](https://atom-editor.cc/), [Sublime](https://www.sublimetext.com/download), [jEdit](https://www.jedit.org/), or even [Notepad++](https://notepad-plus-plus.org/) etc. will also work (although without most of the features that make us love Oxygen).
* One advanced option, including plugins for XML validation and content completion is Visual Studio Code; installation instructions follow:
  * Download and install [Visual Studio Code](https://code.visualstudio.com/download), and check that you are able to open and edit text files.
  * Within VSC, please go to the **Extensions** button on the left bar (5th button down) and in the "Search Extensions in Marketplace" field enter **XML**. Of the many plugins offered, install the plugin "XML (XML Language Support by Red Hat)". Then in the same field enter **tei** and install the plugin "tei-publisher-vscode (Visual Studio Code extension to support TEI editing)".
  * You will need to **restart your computer** (not just the software) after installing these plugins.

## Where to find out more about EpiDoc

* First call: [EpiDoc Guidelines](https://epidoc.stoa.org/gl/latest/)
* A friendly place to ask humans for help: [Markup mailing list](https://lsv.uky.edu/archives/markup.html)
* Good starting bibliography: [EpiDoc | Wikipedia](https://en.wikipedia.org/wiki/EpiDoc)
* Technical information: [EpiDoc | Digital Classicist Wiki](https://wiki.digitalclassicist.org/EpiDoc)
* If you're really keen to read more about EpiDoc and digital epigraphy:
  * Gabriel Bodard & Polina Yordanova. 2020. "Publication, Testing and Visualization with EFES: A tool for all stages of the EpiDoc editing process." _Studia Digitalia Universitatis Babeș-Bolyai_ 65.1 (2020), pp. 17–35. Available: https://doi.org/10.24193/subbdigitalia.2020.1.02
  * Hugh Cayless & Charlotte Roueché. 2009. "Epigraphy in 2017." _Digital Humanities Quarterly_ 3(1). Available: http://digitalhumanities.org/dhq/vol/3/1/000030/000030.html
  * Julia Flanders & Charlotte Roueché. 2006. "Introduction To Markup For Epigraphers." _Stoa Review_ 2021-08-19. Available: https://blog.stoa.org/archives/4084
  * Lisa Anderson & Heidi Wendt. 2014. "Ancient Relationships, Modern Intellectual Horizons: The practical challenges and possibilities of encoding Greek and Latin inscriptions." In ed. M.T. Rutz & M.M. Kersel, _Archaeologies of Text: Archaeology, Technology, and Ethics._ Oxbow Books. Pp. 164–175.