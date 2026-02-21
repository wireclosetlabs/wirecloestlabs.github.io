---
author: 
  - Andrew
layout: post
title: Installing Ruby with mise on Fedora 42+
---

Even using [mise-en-place](https://mise.jdx.dev/) version manager, installing ruby on Fedora 42 machines is not as simple as other tools.

## Prerequisites

{% highlight bash %}
# Group Installs
sudo dnf group install \
  c-development \
  development-tools

# Additional Packages
sudo dnf install -y \
  bzip2 git-core libffi-devel libyaml-devel ncurses-devel openssl \
  openssl-devel patch perl-File-Compare perl-FindBin perl-lib readline-devel \
  ruby-devel rust zlib-devel
{% endhighlight %}

Finally, install Ruby:

{% highlight bash %}
mise use -g ruby@latest
{% endhighlight %}
