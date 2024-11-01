## Locally
1. Go to your local git installation of astrohack.
2. Checkout the main branch.
3. Merge the astrohack-dev branch onto main to bring in the latest developments.
4. Run the release script choosing the apropriate version bumping,
   minor (default), major or revision (Make sure to cleanup any
   notebook data before running this script so that notebook reflects
   actual user experience with downloads).
5. Push the changes to github if this was not done by the release script
6. Checkout the astrohack-dev branch and merge main onto it to bring
   the version bump to atrohack-dev.


## Github

1. Create a new release from the astroHACK front page.
![](https://github.com/casangi/astrohack/assets/2530451/63243b04-b23d-4576-bf7e-c633a3610263)
2. Choose the latest tag (the one with the recently bumped version number).
3. Add the exact same version number to the "Release Title".
4. Add a summary of latest developments to the release description.
5. Check the "Set as a pre-release" box at the bottom, beneath the
   attachments prompt.
6. Publish release.
![release_screen_box](https://github.com/casangi/astrohack/assets/2530451/ce25c07b-8a01-4561-adb5-0b6fe3467f9a)

## Readthedocs
1. Go to the [readthedocs](https://astrohack.readthedocs.io/) page and navigate to the builds section in the bottom left corner of the page.
![readthedoc_front_box](https://github.com/casangi/astrohack/assets/2530451/e6667216-4ba3-4db1-ad33-8dfdd08b9664)

2. Look at the builds and be sure that the latest build is started and passing.
![readthedocs_build](https://github.com/casangi/astrohack/assets/2530451/9b93fdf1-dae7-4bbd-9c88-aa3f7aba23ef)
## PYPI & Beyond

1. Check [pypi](https://pypi.org/project/astrohack/) to see that the latest version of thee code appears.
![pypi](https://github.com/casangi/astrohack/assets/2530451/d3506c24-d00a-44ef-976a-37e93c110528)

2. Lastly, run the [stakeholder notebook](https://colab.research.google.com/github/casangi/astrohack/blob/main/docs/tutorial_vla.ipynb) hosted on google-colab to be sure there are no errors. This may fail due to problems with colab's implementation of matplotlib which not always compatible with astrohack.








