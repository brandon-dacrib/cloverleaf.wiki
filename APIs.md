### /say
The /say API basically takes a text input, and says it audibly by using the google translate api. 
sample usage:

ruby
```ruby
require 'net/http'
result = Net::HTTP.get(URI.parse('http://yourserver:4567'), '/say/hello%20world')
```
bash
```bash
wget -O /dev/null http://yourserver:4567/say/hello%20world
```
python
```python
import httplib2
resp, content = httplib2.Http().request("http://yourserver:4567/say/hello%20world")
```

### /do
### /notify
### /play