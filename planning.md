

My plan is to put out a GNOME 45 release as soon as possible, and then subsequence releases to address a few things:
 a) any identified bugs, or appripiate MR.
 b) updated translations
 c) changes to make the code easier to maintain (code cleanup + some ci/tests)
 d) I can imagine some features additions could be on the roadmap at somepoint to make openweather the one true way to get weather, but this is unscoped at the moment.


I have the following questions for you

1) what involvement do you want to have in the short term?  Code review?  Planning?  Nothing?  

1a) I asked  gnome guys if there can be shared account ownership inside extensions, but that's not possible, so either you would be involved, or at least that would be transistioned.  If we transistioned the permissions inside e.g.o, I'm happy to establish that this is temporary from the get go. 
    https://gitlab.gnome.org/Infrastructure/extensions-web/-/issues/269
    https://gitlab.gnome.org/Infrastructure/extensions-web/-/issues/43

2) What is your normal release process?  
2a) is there a testing matrix (linux vs. freebsd/x11 vs. wayland)
2b) test plan? (location change, i18n changes, gnome theme changes, etc.)

3) is there a roadmap, wishlist, goals,  anti-goals that you had in mind?  Both for the extension, prefs, and sdlc/release areas.

4) What is your thoughts about pre-gnome 45 releases?  I generally don't intend to do much, if anything, for earlier releases, but I suppose there will be a bunch users that will not get gnome 45 for a while.

Whatever feedback you can give me, will allow me to put together a appropiate plan and get to work.
