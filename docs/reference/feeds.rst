..
    This file is part of listparser.
    Copyright 2009-2026 Kurt McKee <contactme@kurtmckee.org>
    SPDX-License-Identifier: MIT

feeds
=====

The ``feeds`` attribute contains a list of all of the feeds in the subscription list.

For OPML feeds, ``feeds[i].url`` contains the feed's ``xmlUrl``.
When the outline also has a non-empty ``htmlUrl``, ``feeds[i].html_url``
contains the website URL. If a feed appears more than once, the first
non-empty website URL is retained.

..  seealso::

    * :doc:`feeds[i].categories <object-categories>`
    * :doc:`feeds[i].tags <object-tags>`
    * :doc:`feeds[i].title <object-title>`
    * :doc:`feeds[i].url <object-url>`
