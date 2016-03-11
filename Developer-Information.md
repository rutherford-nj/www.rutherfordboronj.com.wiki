![Build Process](images/build-process.png)

## Jekyll

## Travis CI

The configuration for Travis CI can be found [in the repository](https://github.com/rutherford-nj/www.rutherford-nj.com/blob/master/.travis.yml).

## Google Cloud Storage

There are two buckets that host all of the content on the site.

### www.rutherford-nj.com

The main content for the site is hosted in a bucket named [www.rutherford-nj.com](https://console.cloud.google.com/storage/browser/www.rutherford-nj.com/?project=rutherford-nj). This bucket is automatically updated with the results of the `jekyll build` by Travis CI.

### static.rutherford-nj.com

There is a second bucket for files which do not need to be part of the version control named [static.rutherford-nj.com](https://console.cloud.google.com/storage/browser/static.rutherford-nj.com/?project=rutherford-nj). Large files (primarily PDFs) are stored here. This is to make managing these files slightly easier, as well as avoid creating a large git repository.