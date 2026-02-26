# Provide us with a technical workflow (diagram with textual representation) in terms of Xsweet architect and its source code?

There are two main parts of XSweet: first, the XSLT scripts that transform a DOCX file into an HTML one, second, the Cokoapps/XSweet microservice that calls the scripts in order. A small part of XSweet-related functionality is also implemented directly inside of Kotahi (primarily code cleanup). 
Visual explanation

Here’s a diagram that shows how things are processed:

![Frame_1](uploads/c9403539b9255d0f9ed942c082c84f38/Frame_1.png)

Content starts in Kotahi as an uploaded DOCX. That DOCX is sent to Cokoapps/XSweet (with flags if required); it’s unzipped, and run through the XSweet pipeline (XSweet/Editoria Typescript/HTMLevator). If there are flags requiring additional math cleanup (for example), post-processing happens inside Cokoapps/XSweet. Images are converted to inline base64 strings. The result is a single HTML file, which is then sent back to Kotahi. At that point, more post-processing could happen in Kotahi. 

## XSweet

 > Repo: https://gitlab.coko.foundation/XSweet
 > Documentation: https://xsweet.org/

XSweet consists of three different libraries of XSLT transformations. The main XSweet library (XSweet/XSweet) transforms DOCX to HTML, while Editoria Typescript and HTMLevator provide further refinements. The files in this repo are XSLT scripts. The main branch in each of them is wax2, not master; the different branches of these repos do different things. 

## Cokoapps/Xsweet

 > Repo: https://gitlab.coko.foundation/cokoapps/xsweet/

Cokoapps/XSweet  is a microservice run by Kotahi and Editoria/Ketida/Ketty to use XSweet. It is a Dockerized server that performs XSweet transformations on demand. When Cokoapps/XSweet is installed, Node and Java are installed; ZIPs of the current wax2 branch of the repos from XSweet are downloaded (look in the Dockerfile for details). When a DOCX is sent to the microservice, the DOCX is unzipped and the XML is run through a pipeline. The main pipeline that it runs is this one: 

https://gitlab.coko.foundation/XSweet/XSweet/-/blob/wax2/applications/PIPELINE.xsl?ref_type=heads

That runs, in sequence, 18 different XSLT transformations on the unzipped DOCX. While that pipeline is in the XSweet/XSweet repo, it’s calling XSLT scripts that are part of Editoria Typsecript and HTMLevator. The README for the Cokoapps/XSweet repo gives a basic idea of how it works.

There are some further transformations done by Cokoapps/XSweet. Images are converted to base64 representations, so that what’s sent back is a single file with images inline. (Another way to do this might be to send back a zip file with images included, though it would then need to be unzipped on the Kotahi end.) If there’s evidence that MathType is used, a Ruby-based MathType script is run on the .WMF files, converting them to LaTeX which can be sent back inline. The most important file to look at is this one: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/server/api/useCase.js?ref_type=heads – Cokoapps/XSweet takes input in a number of different ways (sync/async, single file/multiple files), but all send them to this shell script: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/scripts/execute_chain.sh?ref_type=heads – which uses Saxon to run the pipeline on the extracted DOCX.


## Kotahi

On the Kotahi side of things, there are some further cleanups that are done inside of the upload functionality on the client side: https://gitlab.coko.foundation/kotahi/kotahi/-/blob/main/packages/client/app/components/component-submit/src/upload.js?ref_type=heads – most of this could be implemented in Cokoapps/XSweet, though it is Kotahi-specific cleaning that isn’t being used by Ketty/Ketida/Editoria. 

It’s also worth noting that the HTML that comes out of XSweet is not 100% the same as what will be shown inside of Wax. Wax has its own schema that is based on the HTML that can come out of XSweet; if anything is in the HTML from XSweet that Wax does not recognize, it will be dropped. While, for example, XSweet could be changed to add color style settings to character formatting, that character formatting would be dropped unless it was also added to the XSweet schema. The reason for this is to constrain the HTML vocabulary used in Kotahi so that we know we can correctly export everything to JATS etc.

# Cokoapps/XSweet technical workflow

 > Repo: https://gitlab.coko.foundation/cokoapps/xsweet/

The Cokoappss/XSweet microservice is doing a lot of the heavy lifting with XSweet. Here’s how files pass through there.

## 1. The API

The API is set up here: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/server/api/api.js?ref_type=heads – there are four endpoints that can be used, /api/v1/async/DOCXToHTML, /api/v1/sync/DOCXToHTML, /api/v1/async/DOCXToHTMLAndSplit, /api/v1/sync/DOCXToHTMLAndSplit. The DOCXToHTMLAndSplit are not used by Kotahi; those are used by Editoria/Ketida/Ketty to split book files into separate versions. There are sync and async versions of the API; Kotahi is using the sync version. So the only one we care about is /api/v1/sync/DOCXToHTML. 

## 2. The Controller

The controller is here: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/server/api/controllers.js?ref_type=heads – specifically the function starting at line 70. This is what happens when the microservice receives a DOCX from Kotahi. We check for two flags – useMath and useBox. If other flags are being used, those should be set up here. Those get passed along to the DOCXToHTMLSyncHandler function.

## 3. The Handler

The handler is here: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/server/api/useCase.js?ref_type=heads – we start at line 39. It gets a file path and a couple of flags. It unzips the file, which will give us a place where we know we can find Word XML. Then the big thing happens at line 77: that executes execute_chain.sh, which is a shell script which runs XSweet proper.  

## 4. execute_chain.sh

This file can be found here: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/scripts/execute_chain.sh?ref_type=heads – it’s a BASH script. It runs two different XSLT pipelines – PIPELINE.xsl, and html-polish/html5-serialise.xsl. The first one is the main one; it goes through all the XSLT transformations. The second one is just HTML cleaning. These scripts are XSweet itself; documentation on what they do should be looked for in the XSweet repo. If they run correctly, there is a .html file that can be returned. If not, an error is returned.

## 5. Back to the Handler

Now we have an HTML file, which can be further processed. In line 117 of useCase.js, we check if the useMathCleaner flag has been set. If that’s the case, we look to see if there are any .WMF files in the Word images directory, which might be the result of MathType equations. If we find them, another BASH script ( https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/scripts/mathtype/processwmffiles.sh?ref_type=heads ) is run. That runs a Ruby gem that will convert MathType WMF files to MathType XML; the MathType XML is then converted to TeX files. At the end of that, the TeX files are integrated in the HTML, so we have a single HTML file at the end of line 268. 

A couple of further cleaning functions are run here – imagesHandler and ContentFixer, which clean the HTML a bit to make it more Wax-friendly.

We’re also doing further math cleaning in Cokoapps/XSweet – if the useMathCleaner flag is set, we run a function called mathFixer, which can be found here: https://gitlab.coko.foundation/cokoapps/xsweet/-/blob/master/server/api/helpers.js?ref_type=heads . HTMLevator tends to incorrectly see display equations as headers, resulting in markup like `<h4><math-inline>[math equation]</math-inline></h4>`; this converts that to the more desirable `<math-display>[math-equation]</math-display>`.

And if the useBox flag is set, we run boxFixer. 

The final result is a single HTML file. This is sent back to Kotahi in line 277.

# XSweet basics

XSweet is complicated. The point at which to start looking is PIPELINE.xsl, specifically this version:
https://gitlab.coko.foundation/XSweet/XSweet/-/blob/wax2/applications/PIPELINE.xsl?ref_type=heads
This is the file that’s run by Cokoapps/XSweet on a DOCX. Lines 10–29 are the transformation sequence, which are all the scripts that are run in sequence. These come from the three main libraries (XSweet/Editoria Typescript/HTMLevator), though those libraries are interleaved. Working through that list will show you what’s actually being done.

## Debugging XSweet

A good method of debugging XSweet is to run the Cokoapps/XSweet microservice locally. When this is installed, it will download ZIP files of the XSweet repos onto its Docker volumes; those files can be edited locally from inside of Docker. Use Postman or something similar to send DOCX files to the microservice and to see the results. 

It can be complicated to figure out which script is making a change in the chain – often it’s several of them operating in sequence! Commenting out a block of them may be helpful to pinpoint where things are happening.

# Possible issues going forward

A couple of things that might be changed about XSweet going forward:

 - Header structuring.. XSweet makes a lot of guesses about how a Word document should be structured; some of these are correct, though some of these are off the mark, especially when the content is more like a paper than a book. In particular, equations (and dispaly equations) are poorly handled.

 - Word drawings/EMF/WMF. One thing we’re not handling is anything that’s been made with Word’s drawing tools, which can come out as Word Drawing XML (not converted by XSweet), or as an EMF or WMF files. EMF and WMF are proprietary formats; there are libraries to convert them, but they don’t seem well maintained, and might be hard to integrate with XSweet. That might be worth doing. Converting Word Drawing XML to SVG (or something similar) is also theoretically possible, though it would be a lot of work.

It’s also possible that a good critical readthrough of the XSweet code might be useful. This is optimized for book production, not dealing with journal articles, and there might be some things that could be changed to deal with that.

# Suggest us best practices to create a new feature with Xsweet mainly /other components with coko-kotahi.

There are basically three places that changes can happen:

 - In the main XSweet library
 - In the Cokoapps/Xsweet microservice
 - In Kotahi itself

The way in which Kotahi and Ketty use the  main XSweet library is just a pipeline: DOCX goes in, HTML comes out. There aren’t any settings. So making changes in 1 should be done if it’s a change that should affect everything using the service – expanding table support would be a good example.

The Cokoapps/XSweet microservice calls the XSweet pipeline. It can feasibly use different pipelines; it can also do some post-processing. Dealing with Mathtype, for example, is handled here – what comes out of the XSweet library are .WMF images. Cokoapps/XSweet can check if there are any WMF images coming out of XSweet and feed them to the MathType converted to turn them into LaTeX. You can also add flags to the API for the microservice, so if a new feature is added, it might only be used by Kotahi and not Ketty (or older installations of Kotahi/Ketty).

Finally, you can change the HTML in Kotahi itself. Sometimes the HTML that’s coming out of Cokoapps/XSweet is deformed in some way – this seems particularly true of math equations – and it’s not very hard to manipulate the HTML to fix things. This is often the fastest way to implement a change, though in practice probably a little slower for the user, because it’s happening client-side. I’d avoid that if possible.

I think generally I would argue in favor of changing things in 2. Generally XSweet itself is reasonably solid, though I think it makes a lot of unnecessary errors in assigning header levels. If that was seen as a problem, that’s probably best fixed in 1. If you want to convert Word art to HTML/SVG or something, that’s probably best handled in 1 as well (though that’s a big project). 

In terms of debugging, a good way to do this is to run Cokoapps/XSweet, then edit the pipeline file that XSweet is using internally to disable some of the various XSLT files that are being used. Because there are so many transformations being run in the pipeline, it can be tricky to figure out where a change is happening, and isolating different steps can be useful. If functionality is to be added to XSweet itself, this might be as simple as just adding to the pipeline. 

# Is a DOCX file being converted into XML and then into HTML in Xsweet?

No. DOCX when unzipped contains OPC XML; it also can contain other types of XML (for drawings or equations etc.) When it comes to XSweet, it’s unzipped, and then an XSLT pipeline converts it through a series of steps into HTML. (More precisely, it’s not strict HTML, it contains things like `<math-inline>` and `<math-display>` which are used to wrap LaTeX equations, but not part of the HTML spec.) 