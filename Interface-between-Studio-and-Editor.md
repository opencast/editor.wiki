It would be great to somehow make the video editor and Opencast Studio work together. Ideally, Studio users could just open their local recording in the editor (without uploading anything!), cut and edit it, and finally upload it via Studio (including the corresponding cutting information).

There are two main ways (that I can see) to make that work:


## Editor as a library

Structure the editor in such a way that it can be included into another project on the source level. For example, maybe there is a React component that Studio could import and just use. That sounds kind of cool, but I see a couple of problems in practice.

- This probably makes the development process quite a bit more complicated, as we have to consider everything in the context of a standalone app and a library.
- For interoperability (and to make sure the Studio JS bundle won't get essentially twice as large), both projects have to use the same React version (I think). That probably applies to a couple of other dependencies as well. This sounds like a coordination nightmare. And the inter-dependency of both projects probably slows down overall development, too.


## Editor accepts local blobs

In this solution, the Editor and Studio are basically completely independent from one another. They can even be deployed on different domains. Instead, Studio includes the editor by opening it in an `<iframe>` or a popup window. With that, Studio and the Editor can communicate via `Window.postMessage`. In a small test I verified that one page can actually send a `Blob` to another page opened in an `<iframe>`. Furthermore, the actual blob data is not copied, which is great for large recordings. Check [this Q&A](https://stackoverflow.com/q/64444294/2408867) for more information.

This means the editor must be able to:

- Work with local and remote video files. Either the editor receives an Opencast video ID and gets a remote URL to the video via API, or the editor receives a blob and creates an URL to the video via `URL.createObjectURL`.
- The core of the editor should not assume the video to be part of a remote Opencast event.
- Pass back the "editor project" (i.e. the cut marks and all the edit information) to Studio somehow. So again, the core editor should only export that information in some way, and some other code then either sends it back to Studio OR to the Opencast server.


---

My personal guess is that the latter option is easier actually. This separation of core editor and "parts that talk to Opencast" might be a good idea regardless. And that separation would also largely be required for the "editor as a library solution".
