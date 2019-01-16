# Background

The SciTools organisation requires contributor license agreements (CLAs) for all contributions to its projects.
Since SciTool's inception this has always been an expectation, but [the CLA RFC](https://github.com/SciTools/scitools.org.uk/pull/209) made this requirement explicit, as documented at https://github.com/SciTools/scitools.org.uk/tree/master/documents/scitools_licensing.md.

The scope of this page is to describe the process of _ensuring compliance_ with the aforementioned document.

## How do we confirm that there is an appropriate CLA for a requested change?

A web service, implemented in https://github.com/SciTools-incubator/scitools-cla-checker, runs on each and every pull request (PR) submitted to SciTools (and SciTools-incubator). It is responsible for updating the PR with an indication of whether a CLA exists for all of the changes (commits) being proposed.

## Where can I see a list of all of those that have signed the CLA?

A JSON document containing a list of those who have signed the CLA can be found at https://script.google.com/macros/s/AKfycbwqZ0JLlOKJEcvYUYFXo77o6nux9tSHvOJISUnk3yHi-Bk0Qanz/exec.

This is the canonical source of those who have completed https://scitools.org.uk/cla/v4/form. It is a direct and live export of the Google form results that is populated upon completion of https://scitools.org.uk/cla/v4/form.

For those with access to the scitools.org.uk Google account, visiting https://script.google.com/home will present a number of scripts. The script providing the aforementioned service is entitled "List GH handles of CLA signatories".

## How does the CLA signing form work?


