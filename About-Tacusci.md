# About Tacusci v1.0.0
* Why did you write it (or didn't use an existing solution)?

I created this yet another CMS solution as I wanted a CMS that I knew I would actually want to use
and find fun using. This CMS is unique in that its API can be easily directly accessed from any pages
that a user creates, and this API can easily be extended with new features added.

I don't like the idea of having to install multiple plugins to provide additional basic functionality
to a website (which for example WordPress relies heavily on), such as language options, placeholder pages,
even elements that are trivial to add to a page such as Google Analytics and recapture services, etc. This
same issue applies when even the theming of websites becomes dependent on plugins used and they cannot conflict
with other plugins which provide additional functionality completely separate to theming...

Having a lot different plugins installed to manage increases exponentially the risks to the security of a website
as you may be including horribly security hole-ridden code as a 3rd party plugin. The plugins used are normally
frequently tested, updated and patched since they normally have a lot of users and developers who contribute back
by submitting fixes etc., but websites can become intrinsically tied and completely dependent on certain plugins,
which might even drop of mainstream use for whatever reason and no longer receive important security updates.

Due to the nature of the mainstream CMS community a great deal of 'web devs' that use a CMS (again, for example WordPress)
actually would otherwise have no idea about how to even go about making a website without a CMS, and therefore
the actual technical and fundamental knowledge that you'd expect a 'web dev' or a company that provide 'web dev' services
to haveis greatly lackng, and it turns out that they don't actually know what they're doing, and would be completely lost
without this or that plugin or indeed WP/a CMS at all.

Whilst I am planning on making the CMS more friendly to authors and content creators to embed their raw text content
into web pages created by this CMS, basic HTML knowledge will still be required by someone to properly use this CMS.

The Tacusci API includes and will include more in the future a way to be able to communicate with the application
from template pages that users create. Also since the whole application is all compiled it is inherently faster
than other CMSs that are built using scripting languages. Since the API functionality within a specific version is
(at least currently) is not mutable and often read only for certain aspects this makes everything more secure,
and provides a clear separation from the base CMS code and API code.

* Who should be using it, and for what reasons?

Anyone who wants a CMS that is simple to set up, and only requires a separate database server. Currently this CMS
is not specifically targeted to non technical users, so by default it is more friendly for advanced web designers and
'web devs'. If you want a fast, response, easy, intuitive (hopefully), and simple to use CMS this might be for you.