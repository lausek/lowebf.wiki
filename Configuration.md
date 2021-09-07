Site configuration is done inside `data/config.yaml`. You are free to put in whatever values your homepage needs. Only the `lowebf` section is reserved and defines how the framework operates:

| Value | Description | Default |
| ----- | ----------- | ------- | 
| `lowebf.cacheEnabled` | Enable Twig template caching | true |
| `lowebf.debugEnabled` | Enable debugging | false |
| `lowebf.routePath` | Relative script path where the `route` module is run | `/route.php` |

### Example

```yaml
lowebf:
    cacheEnabled: false
    routePath: "/routing.php"

...

site:
    title: "Your site title"
```