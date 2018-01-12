Create the `footer` format in `_Library/global/formats` and add this code:

````velocity

#set($socials = $_XPathTool.selectNodes($contentRoot, "social-link"))
#set($customs = $_XPathTool.selectNodes($contentRoot, "custom-link"))

## $_PropertyTool.outputProperties($socials) 

#if ($socials.size() > 0)
<div class="social-media">
    #foreach ($item in $socials)
        
        #set($url = $item.getChild("url").value)
        #set($site = $item.getChild("site").value)
        
        <a href="${url}"><i class="fa fa-${site}" aria-hidden="true"></i></a> 
    #end
</div>
#end

#if ($customs.size() > 0)
<div class="links">
    #foreach ($item in $customs)
        
        #set($text = $item.getChild("text").value)
        #set($site = '')
        #if ($item.getChild("page").getChild("content"))
            #set($site = $item.getChild("page").getChild("path").value)
        #else
            #set($site = $item.getChild("url").value)
        #end
    
        <a href="${site}">${_EscapeTool.xml($text)}</a> 
    #end
</div>
#end

````

