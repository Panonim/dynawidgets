# Reddit

Displays posts from a subreddit. It looks the same and uses the same options as Dynacat's former built-in `reddit` widget, but gets its posts from [rred](https://github.com/rredtech/rred), which you host yourself.

`vertical-list` with `show-thumbnails` and `show-flairs`

![](images/preview.png)

`horizontal-cards`

![](images/horizontal-cards.png)

`vertical-cards`

![](images/vertical-cards.png)

## Configuration

```yaml
- type: dynawidgets
  widget: reddit
  title: r/selfhosted
  title-url: https://www.reddit.com/r/selfhosted/
  url: ${RRED_URL}
  cache: 30m
  update-interval: 25m
  options:
    subreddit: selfhosted
    # Optional
    style: vertical-list
    show-thumbnails: true
    show-flairs: true
    sort-by: hot
    limit: 15
    collapse-after: 5
```

## Environment variables

| Variable | Description |
| --- | --- |
| `RRED_URL` | Address of your rred instance without a trailing slash, such as `http://192.168.1.10:18765`. `localhost` does not work when Dynacat runs in Docker. |

## Options

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `subreddit` | string | | The subreddit to show. Required unless `url` points to a listing. |
| `style` | string | `vertical-list` | `vertical-list`, `horizontal-cards` or `vertical-cards`. |
| `show-thumbnails` | boolean | `false` | Show thumbnails next to posts. Only for `vertical-list`. |
| `show-flairs` | boolean | `false` | Show post flairs. Only for `vertical-list`. |
| `limit` | integer | `15` | Maximum number of posts, up to 100. |
| `collapse-after` | integer | `5` | Posts visible before "SHOW MORE", `-1` to never collapse. Only for `vertical-list`. |
| `comments-url-template` | string | `https://www.reddit.com/{POST-PATH}` | Link used for comments. Placeholders: `{POST-PATH}`, `{POST-ID}` and `{SUBREDDIT}`. |
| `sort-by` | string | `hot` | `hot`, `new`, `top` or `rising`. |
| `top-period` | string | `day` | `hour`, `day`, `week`, `month`, `year` or `all`. Only when `sort-by` is `top`. |
| `search` | string | | Show posts from the subreddit that match these keywords. `rising` is treated as `hot`. |
| `extra-sort-by` | string | | `engagement` puts posts with the most points and comments first, favoring recent ones. |

`proxy`, `request-url-template` and `app-auth` from the built-in widget are not available, because rred makes the requests to Reddit.

## Using a listing URL

Instead of setting `subreddit`, you can point `url` at any rred listing. `sort-by`, `top-period` and `search` have no effect in that case, and more than 25 posts need `?limit=` in the URL:

```yaml
- type: dynawidgets
  widget: reddit
  title: r/selfhosted
  url: ${RRED_URL}/r/selfhosted/hot.json
  cache: 30m
```

## API token

If `api_token` is set in rred, pass it as a header:

```yaml
- type: dynawidgets
  widget: reddit
  url: ${RRED_URL}
  headers:
    Authorization: Bearer ${RRED_TOKEN}
  options:
    subreddit: selfhosted
```

## Troubleshooting

- **Timeout on the first load:** rred opens a browser to fetch a subreddit it has not cached yet, which can take longer than Dynacat waits. The widget retries by itself. Adding the subreddit to rred's schedule avoids it.
- **Image posts link to the wrong address:** set `RRED_PUBLIC_BASE_URL` in rred to an address your browser can reach. Thumbnails work either way.
