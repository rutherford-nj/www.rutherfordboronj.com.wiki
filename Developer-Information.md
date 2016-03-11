## GitHub

The site is managed almost entirely through GitHub. The [rutherford-nj/www.rutherford-nj.com repository](https://github.com/rutherford-nj/www.rutherford-nj.com) houses the configuration for a Jekyll-based website, which automatically publishes to www.rutherford-nj.com (see the section on Travis CI below).

## Jekyll

Jekyll is a program that makes building template-based, blog-aware websites easy, without the need for a database or application server running. When `jekyll build` is run, the contents of the GitHub repository are converted into a static website which can be served from any simple web server (or cloud based hosting, as described below in Google Cloud Storage). Further documentation on Jekyll can be found on the [Jekyll website](http://jekyllrb.com/).

## Travis CI

The configuration for Travis CI can be found [in the repository](https://github.com/rutherford-nj/www.rutherford-nj.com/blob/master/.travis.yml).

![Build Process](images/build-process.png)

## Google Cloud Storage

There are two buckets that host all of the content on the site. Both buckets are managed within the Google Cloud Platform project [rutherford-nj](https://console.cloud.google.com/home/dashboard?project=rutherford-nj).

### www.rutherford-nj.com

The main content for the site is hosted in a bucket named [www.rutherford-nj.com](https://console.cloud.google.com/storage/browser/www.rutherford-nj.com/?project=rutherford-nj). This bucket is automatically updated with the results of the `jekyll build` by Travis CI.

### static.rutherford-nj.com

There is a second bucket for files which do not need to be part of the version control named [static.rutherford-nj.com](https://console.cloud.google.com/storage/browser/static.rutherford-nj.com/?project=rutherford-nj). Large files (primarily PDFs) are stored here. This is to make managing these files slightly easier, as well as avoid creating a large git repository.