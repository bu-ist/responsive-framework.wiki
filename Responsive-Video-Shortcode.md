

This shortcode embeds a BUniverse video with responsive styles. All embeds should be done using this shortcode.

Required:

    vid – the ID of the video you want to grab from BUniverse. Youtube is not supported.
        You can get this from the URL of the video’s page on BUniverse, like so: http://www.bu.edu/buniverse/view/?v=F5Utqxw

Optional:

    id – Gives the video wrapper an HTML ID of your choice.
    class – Gives the video wrapper the classes of your choice. Multiple allowed.
    width – Assigns a max-width style to the video. (Use the classes below instead for best results.)
    height – Assigns a max-height style to the video. (Use the classes below instead for best results.)
    caption – A caption for your video.

Example code:
Note: You should always use the break shortcode after any element that will not take up the full width to ensure your floats clear properly.

```
[buniverse vid="F5Utqxw" class="col-full col-xs-half col-sm-two-third"]
```

Example output:
Resize this page to see how the classes in this shortcode affect the layout of the video.

Controlling the size of the video

You’ll find that with different pages, you’ll sometimes want different widths to accomodate the layout of the page. We’d recommend using this video next to a callout shortcode, followed by the break shortcode to clear your floats.

Use the following classes to control the width of the video at various breakpoints:

    col-quarter – Takes up 1/4 of the parent container’s space at all sizes
        col-xs-quarter – Same as above, but starts after small mobile phone size
        col-sm-quarter – Same as above, but starts after small tablet/large mobile phone size
        col-md-quarter – Same as above, but starts after tablet/small desktop size
    col-third – Takes up 1/3 of the parent container’s space at all sizes
        col-xs-third
        col-sm-third
        col-md-third
    col-half – Takes up 1/2 of the parent container’s space at all sizes
        col-xs-half
        col-sm-half
        col-md-half
    col-two-third – Takes up 2/3 of the parent container’s space at all sizes
        col-xs-two-third
        col-sm-two-third
        col-md-two-third
    col-three-quarter – Takes up 3/4 of the parent container’s space at all sizes
        col-xs-three-quarter
        col-sm-three-quarter
        col-md-three-quarter
    col-full – Takes up the full width of the parent container at all sizes
        col-xs-full
        col-sm-full
        col-md-full

