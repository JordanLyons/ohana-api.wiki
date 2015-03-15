Ohana API uses [ActiveModel Serializers](https://github.com/rails-api/active_model_serializers) (version 0.8.1) to generate the JSON output.

The attributes returned by each endpoint are defined in the various [serializers](https://github.com/codeforamerica/ohana-api/tree/master/app/serializers).

To add or remove attributes from a particular endpoint, edit the appropriate serializer. The two main serializers are `locations_serializer`, which is what the `search` endpoint uses, and the `location_serializer`, which is used when you query a particular location.

For example, if you want to include the `regular_schedules` and `holiday_schedules` entities in search results, you would add the following to `locations_serializer`:
```
has_many :regular_schedules
has_many :holiday_schedules
```
Because `location_serializer` inherits from `locations_serializer`, you would then also want to remove those same two lines from `location_serializer`.