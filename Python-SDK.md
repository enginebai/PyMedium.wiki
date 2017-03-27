# PyMedium Python SDK

This sdk provides python client of *PyMedium* to allow developers to integrate Medium API into their applications. 

## Installation
To install PyMedium, simply:

```shell
$ pip install pymedium
```

## Usage

Begin by importing the Medium module:

```shell
>>> from pymedium.medium import Medium
>>> medium = Medium()
```

### Profiles
Get the user and publication profiles:

```shell
>>> user = medium.get_user_profile("enginebai")
>>> user
{
    "twitter": "enginebai",
    "facebook": "789985027713671",
    "avatar": "1*Y7zH0UM975YmchIO86uIGA.jpeg",
    "username": "enginebai",
    "following_count": 238,
    "display_name": "Engine Bai",
    "followedby_count": 448,
    "publications": [
        {
            "image": {
                "original_width": 591,
                "original_height": 591,
                "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
            },
            "description": "Stories from the mix of designer and developer. 設計與工程的交織，混搭激盪出不同的想像。",
            "logo": {
                "original_width": 591,
                "original_height": 591,
                "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
            },
            "creator_user_id": "3301d32a6bba",
            "publication_id": "275e26e7c1b2",
            "display_name": "DualCores Studio",
            "follower_count": 305,
            "url": "https://medium.com/dualcores-studio",
            "post_count": 0,
            "name": "dualcores-studio"
        }
    ],
    "bio": "Mixtape of developer, designer and startup. Cofounder and developer of DualCores Studio. Follow my technical blog: http://enginebai.logdown.com/",
    "user_id": "3301d32a6bba"
}
>>> user.publications
[
    {
        "image": {
            "original_width": 591,
            "original_height": 591,
            "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
        },
        "description": "Stories from the mix of designer and developer. 設計與工程的交織，混搭激盪出不同的想像。",
        "logo": {
            "original_width": 591,
            "original_height": 591,
            "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
        },
        "creator_user_id": "3301d32a6bba",
        "publication_id": "275e26e7c1b2",
        "display_name": "DualCores Studio",
        "follower_count": 305,
        "url": "https://medium.com/dualcores-studio",
        "post_count": 0,
        "name": "dualcores-studio"
    }
]
>>> publication = medium.get_publication_profile(user.publications[0].name)
>>> publication
{
    "image": {
        "original_width": 591,
        "original_height": 591,
        "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
    },
    "description": "Stories from the mix of designer and developer. 設計與工程的交織，混搭激盪出不同的想像。",
    "logo": {
        "original_width": 591,
        "original_height": 591,
        "image_id": "1*DLixNgsMpK5B74na3EDucQ.png"
    },
    "creator_user_id": "3301d32a6bba",
    "publication_id": "275e26e7c1b2",
    "display_name": "DualCores Studio",
    "follower_count": 305,
    "url": "https://medium.com/dualcores-studio",
    "post_count": 0,
    "name": "dualcores-studio"
}
>>>
```

### Posts

You can get the posts from following source:
1. User
2. Publication
3. Top
4. Tag

```shell
>>> user_posts = medium.get_user_posts("enginebai")
>>> publication_posts = medium.get_publication_posts("dualcores-studio")
>>> top_posts = medium.get_top_posts()
>>> python_tag_posts = medium.get_posts_by_tag("python")
>>> publication_posts
{
    "post_id": "99a3d86df228",
    "post_date": 1478533474858,
    "recommend_count": 354,
    "word_count": 1669,
    "read_time": 7.74811320754717,
    "preview_image": {
        "image_id": "1*zhnQJhNzp-Oal1-GU1EUKw.png",
        "original_width": 608,
        "original_height": 412
    },
    "image_count": 14,
    "title": "Make an android custom view, publish and open source.",
    "response_count": 10,
    "url": "https://medium.com/dualcores-studio/make-an-android-custom-view-publish-and-open-source-99a3d86df228"
}
```
