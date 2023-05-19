
## After submission

After submitting a paper, I save a copy of the submitted pdf file and create a tag for the latest commit to keep a history of that submission.
1. Save the submitted pdf file as `VenueYearX.pdf`, where `X` is submit for the original submission version, `final` for final (camera-ready) version and `rI` for the `ith` revision for additional revisions between the original submission and final (e.g., for jounal).

    ````
    git add icse2021submit.pdf  
    ````

2. Then create an annotated tag for the commit
    ````
    git tag -a icse2021submit -m "ICSE 2021 original submission" commit_hashid (optional)
    git push origin icse2021submit
    git show icse2020submit
    ````

## After rebuttal

After submitting a rebuttal, save a copy of the reviews and rebuttal as a plain text file

````
git add pldi2023-reviews.txt
git commit -am "reviews and rebuttal"
````

