@msporny, For the purpose of documenting the situation, and for all those who did not follow the discussion, I made a writeup of where we are. I actually wonder whether this issue should not be transferred to the vc-wg repo: whatever we do will affect several documents (VCDM, Forgery Defense, Recognized Entities, etc.)
## Management of release candidates for context files

### Background

- The tool used to generate the vocabulary files in ttl, jsonld, and html, i.e., [yml2vocab](https://github.com/w3c/yml2vocab), has been extended to also generate context files. As a test, the context file for VCDM was compared with the previous, 2.0 version and the two were essentially identical, except for minor differences. Starting version 1.13.1, the generated context file is also canonicalized before beautified in a readable format dictated by editorconfig. 
- There are (ill-advised...) implementers who issue products with intermediate versions of the context files. Whether we like that or not (I am not) this has to be taken into account...

### Proposed setup

- Every new version of the context file is denoted with URL ending as `vM.NrcXX.jsonld`. Different versions are stored as static files, as part of the relevant github repository. Ie, a typical vocabulary folder will look like:

    ```
    vocab/
        vocabulary.yml
        template.html
        v2.1rc1.jsonld
        v2.1rc2.jsonld
        ...
        v2.1rc99.jsonld
    ```

    A GitHub action, using yml2vocab, generates the additional files, typically

    ```
    vocab/
        [the files above]
        vocabulary.ttl
        vocabulary.jsonld
        vocabulary.html
        vocabulary.mmd
        vocabulary.context.jsonld
    ```
    
    Where `vocabulary.context.jsonld` will always represent the **latest** version of the context.
- When preparing a new Pull Request for a vocabulary change ***that affects the context***:
    - the reference to the JSON-LD context in the `vocab` block of `vocabulary.yml` must be changed by increasing the release candidate version
    - the submitter has the two choices:
 
      1. If he/she has access to `yml2vocab` locally, the PR should include a copy of the newly generated `vocabulary.context.jsonld` as a new `vM.N.rcXX.jsonld`;
      2. Otherwise, after the PR is merged, someone has to issue a new PR copying the github.io version of `vocabulary.context.jsonld` file as the new `vM.N.rcXX.jsonld`.
- Appropriate redirections will be set up for the context files (see, eg, https://github.com/w3c/vc-wg/issues/18#issuecomment-7495235109)
- When publishing the Recommendation, all these files are copied onto W3C date space to give them a permanent home (adapting the redirections as needed).
