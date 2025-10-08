It is standard practice to add a readme.txt entry in our branches upon completing a task before submitting a merge request.  This is so that it reduces the edits needed to the branch before final release, and so that we don't forget to mention things.

Our 'style' when adding the entries is as follows. Most things will be FEATURE/FIX/TWEAK - the others are rarer:

* FEATURE: A feature is a new capability that is visible, or whose results are visible in a meaningful way to the user. i.e., Not necessarily what a developer would call a feature. Not intended for trivial changes.

* FIX: A bug-fix that touches something that would impact a user's ability to use the plugin's features, or which would break functionality. i.e,. Not necessarily every defect; again, not intended for trivial issues (though, of course, the code fix itself might have been trivial).

* TWEAK: Most other things, except that sometimes things don't quite match, or we want to be more specific or draw more attention to the change, so we put in others, like...

* COMPATIBILITY: An update for compatibility (e.g., upcoming PHP 8.x, or WP version)

* PERFORMANCE: Something that makes things go faster - if we want to draw more attention to it than just a 'tweak'.

* TRANSLATIONS: Related to translations into other languages

* REFACTOR: Hopefully obvious - a refactor is when large amounts of code have been re-organised. I've used this label when "tweak" seemed too small for the scale of the changes being made.

* SECURITY: Hopefully obvious.