# STEP diff demo

When a pull request changes a part's STEP file, it gets a comment that says what changed in the part,
shows a picture of the change, and lists what changed in the requirements the two files state. The
comparison is [Specify](https://github.com/pzfreo/specify-pmi)'s. This repository has parts and pull
requests to see it on, and the steps to set it up on your own parts.

Comments here come from the **Draftwright GitHub App**, which compares the files on Draftwright's
server and posts as `draftwright[bot]`. The app isn't open for anyone to install yet; until it is,
the step-diff GitHub Action below posts the comment from your own repository's CI. The app runs an older
version of Specify, so the comments on the pull requests here differ from the pictures on this page,
which were made with specify-pmi 0.5.0 from the same files.

**See it:** [pull request #2](https://github.com/pzfreo/step-diff-demo/pull/2) makes the flange 2 mm
thicker and the bolt holes 1 mm smaller, and [pull request #8](https://github.com/pzfreo/step-diff-demo/pull/8)
changes only a spindle's AP242 PMI: one position tolerance is tighter, another gives way to two
location dimensions, a perpendicularity is added, and the edge break goes from 0.2 to 0.5 max.
This is the action's comment for #2's files. In the comment, the picture and the "Turn the part round
in 3D" link open the part in the browser:

![The STEP diff comment for pull request #2's files](docs/comment.png)

The comment shows:

- **the summary:** two holes changed, and the rounds and surfaces around them moved with them;
- **the picture:** the new part, with changed faces in orange and the old part's faces in translucent red;
- **the measures:** volume, area and bounding box, before and after;
- **what changed:** each feature, named and placed so it can be found on the part, then what
  happened to it: "depth 11 → 13; diameter 10 → 9";
- **other faces:** those that changed and that no feature above explains.

When the files state requirements as PMI, as #8's do, it also lists the ones added, removed and
changed, and the ones to check because the part changed under them.

### An assembly

**See it:** [pull request #5](https://github.com/pzfreo/step-diff-demo/pull/5) changes two of
gramil's twelve parts: the shaft's tapped mount hole goes 1 mm deeper, and the drive plate's mount
hole goes from Ø2.2 to Ø2.4. Its comment lists the parts that changed, gives each its own "what
changed", and pictures the whole assembly with the changed parts in orange. Its links open the
assembly in 3D, or one part of it.

![The STEP diff comment for pull request #5's files](docs/assembly-comment.png)

### From your own tool

**Try it:** [the hand-off demo](https://pzfreo.github.io/step-diff-demo/handoff/) stands in for a CAD
tool's viewer. Its button opens Draftwright's STEP diff and hands it two revisions, in the browser,
with the few lines of [step-diff/HANDOFF.md](https://github.com/pzfreo/specify-pmi/blob/main/step-diff/HANDOFF.md).
The same page shows `specify-pmi diff` run from a command line, as a snapshot tool would.

## Do the same in your repository

1. **Add the workflow.** Commit this file to your default branch as
   `.github/workflows/step-diff.yml`:

   ```yaml
   # On each pull request that changes a STEP file, comment with what changed in the part, its
   # picture and the requirements added, removed and changed.
   # https://github.com/pzfreo/specify-pmi/tree/main/step-diff
   name: STEP diff
   on:
     pull_request:
       paths: ['**.step', '**.stp', '**.STEP', '**.STP']
   permissions:
     contents: write       # the pictures, on the step-diff-images branch
     pull-requests: write  # the comment
   jobs:
     diff:
       runs-on: ubuntu-latest
       steps:
         - uses: pzfreo/specify-pmi/step-diff@main
   ```

   There's nothing to install and no secret to set; the job's own token is enough.

2. **Commit your parts as STEP files**, wherever you keep them. Each pull request that changes one
   gets the comment, and later pushes update the same comment.

3. **State the requirements in the STEP file (optional).** Tolerances, threads, datums and notes are
   read from each file's PMI, whoever wrote it. A change of material alone is not reported. To add them with Specify, use the editor at
   [draftwright.io](https://draftwright.io) and export the STEP, or `specify-pmi write`.

   Without PMI, the comment still shows what changed, the picture and the measures. No answers file
   is read.

That's all. The action's [guide](https://github.com/pzfreo/specify-pmi/blob/main/step-diff/README.md)
covers its options, what it compares, where the pictures go and its limits, forks among them.
Assemblies are compared part by part, the parts paired by name. [How `diff` works](https://github.com/pzfreo/specify-pmi/blob/main/docs/diff.md)
explains how the two revisions are matched and what each part of the comment means.

## Try it here

A pull request from a fork gets a read-only token, so the workflow can't comment on it. To try it
yourself, fork this repository, add the workflow above, turn on Actions
in your copy, and open a pull request within your copy:

1. Change a dimension in `cast_bearing_unit.py`, for example the flange thickness `A1`.
2. Run `python cast_bearing_unit.py`, with [build123d](https://github.com/gumyr/build123d)
   installed. It rewrites `cast_bearing_unit.step`.
3. Commit the new STEP file on a branch and open a pull request.

## What's here

| File | What it is |
|---|---|
| `cast_bearing_unit.py` | the build123d model; run it to write the STEP file |
| `cast_bearing_unit.step` | the part |
| `cast_bearing_unit.answers.json` | Specify answers from an older version; the action and `specify-pmi` do not read it when comparing |
| `gramil/` | gramil's model, a purfling cutter in twelve parts (pzfreo/gramil) |
| `gramil_assembly.py` | builds `gramil_assembly.step` from it |
| `gramil_assembly.step` | the assembly |
| `spindle.step` | a spindle with AP242 PMI written by Specify, changed in pull request #8 |

The part is build123d's
[cast bearing unit](https://github.com/gumyr/build123d/blob/dev/examples/cast_bearing_unit.py)
(Apache-2.0, by Gumyr): an oval flanged housing with a bearing bore and two bolt holes.

The assembly is [gramil](https://github.com/pzfreo/gramil), a purfling cutter for violin making.
`gramil/`, `gramil_assembly.py` and `gramil_assembly.step` are under the Open Community License v1
([`gramil/LICENSE`](gramil/LICENSE)), not this repository's Apache-2.0. `gramil/` holds the parts of
gramil's model the assembly needs, as gramil has them but for two dimensions set to an earlier
revision's: the pull request changes them to gramil's own.
