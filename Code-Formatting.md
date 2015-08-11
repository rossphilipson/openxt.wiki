It is well known that every programmer has their own preferred style and a burning desire to make all code look the way they want it to look. It is baked into our genetic code. But to keep from re-writing everything under the sun, we have to fight back this primordial urge. These are some basic guidelines for code formatting and style in OpenXT. These guidelines are not written in stone, just in wiki - it will ultimately come down the the programmer in question what is the correct thing to do.

## Work With Existing Format and Style

In general it is practical to just follow the code format and style that exists in the code at hand. In some cases it is vital that this is done. E.g. if a programmer is working in an open source project like Linux or Xen they had better follow the formatting rules or they will never get their code up-streamed. Most mature projects have coding guidelines. Here are a few:

https://www.kernel.org/doc/Documentation/CodingStyle

http://www.xenproject.org/help/contribution-guidelines.html

Aside from things that come from projects outside of OpenXT, most of the code in OpenXT does have some format and style that the author was shooting for. Sometimes it is easy to see what it was and the best practice is to follow along. But sometimes the code is a Wild West mess and really needs some cleaning up. In these cases, a programmer may decide to do a major re-formatting.

## Separate Commit

While working on code, programmers may clean up a bit of formatting here and there (kills some white space, get rid of a tab, correct something minor). In these cases, it is mostly OK to just do this in the same commit or pull request with the actual code modifications that are being done.

On the hand, if a major reformatting is being done too, this should definitely go in a separate commit or pull request. Mixing code changes with reformatting makes it impossible to see what is being changed functionally and thus extremely difficult to review. It also makes it very hard to go back in history to find and fix bugs.
