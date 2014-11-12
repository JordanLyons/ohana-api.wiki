Currently, the DB is populated by [importing the data from a text file](https://github.com/codeforamerica/ohana-api/blob/master/lib/tasks/setup_db.rake) where each line is a JSON object.

**Note that our goal is to replace this JSON-based import script with one that accepts Open Referral-compliant CSV files. We are currently working towards that goal. See [issue #243](https://github.com/codeforamerica/ohana-api/issues/243) for more details.**

The import script expects the file to contain one JSON object per line, without any commas or spaces in between the lines. Each JSON object represents one organization, and all of its locations, and all of the services available at each location. To create associated objects for an entity, add `_attributes` to the end of the association's key. For example, a Location can have many Phones. To create phones for a particular location, the JSON key would be called `phones_attributes`. Take a look at [sample_data.txt](https://github.com/codeforamerica/ohana-api/blob/master/data/sample_data.txt) for a working example.

Below are all the tables and fields/columns that are currently supported. They are meant to be based on the [OpenReferral](https://docs.google.com/a/codeforamerica.org/document/d/1xTqNm3ShgL6vQtknMmkCNJeWapekrLxd1qpEa8WiEIk/edit?pli=1#) specification. Updating the API to match the spec is a [work in progress](https://github.com/codeforamerica/ohana-api/issues/236) since the spec is still being developed.

## Organization

| Name | Type | Requirement | Details |
|:-----|:-----|:---------|:-------|
| accreditations | Array of Strings | optional | A list of accreditations an organization has received. |
| alternate_name | String | optional | Another name this organization might be known by. |
| contacts_attributes | array of objects | optional | Points of contact at the organization. See [Contacts](#wiki-contacts) section for the columns in that table. 
| date_incorporated | Date | optional | The date this organization was incorporated. |
| description | String | required | A description of what the organization does. |
| email | String | optional | The organization's primary email. |
| funding_sources | Array of Strings | optional | A list of sources of funds for an organization. |
| legal_status | String | optional | The conditions an organization is operating under; e.g. non-profit, private corporation or a government organization. |
| licenses | Array of Strings | optional | A list of licenses an organization has obtained to operate legally. |
| name | String | required | Name of the organization |
| phones_attributes | array of objects | optional | Phone numbers for the organization. See [Phones](#wiki-phones) section for the columns in that table. |
| tax_id | String | optional | Tax identifier, such as Federal Employer Identification Number. |
| tax_status | String | optional | Internal Revenue Service tax designation, such as `501(c)(3)` for tax-exempt organizations. |
| website | String | optional | The organization's website |


## Location

| Name | Type | Requirement | Details |
|:-----|:-----|:---------|:-------|
| organization_id | integer | required for CSV files only | The ID of the organization that the location belongs to.
| accessibility | array of strings | optional | Accessibility options available at the location. See [Accessibility](#wiki-accessibility) section for accepted values. |
| address_attributes | object | required unless the location is marked as virtual | Physical address of location. See [Address](#wiki-address) section for the columns in that table. |
| admin_emails | array of strings | optional | Email address for a person allowed to administer the location (via the Ohana API Admin interface for example). |
| alternate_name | String | optional | Another name this location might be known by. |
| contacts_attributes | array of objects | optional | Points of contact at the location. See [Contacts](#wiki-contacts) section for the columns in that table. |
| latitude | float | optional | Latitude portion of the location's coordinates. Note that the app automatically geocodes addresses if the data doesn't include coordinates |
| longitude | float | optional | Longitude portion of the location's coordinates. Note that the app automatically geocodes addresses if the data doesn't include coordinates |
| description | string | required | Description of services provided at the location |
| email | string | optional | General Email address for the location. Emails that belong to contacts should go in the Contact object. |
| holiday_schedules_attributes | array of objects | optional | Holiday hours of operation for the location. See [Holiday Schedules](#wiki-holiday-schedules) section for the columns in that table. |
| languages | array of strings | optional | Languages spoken at the location |
| mail_address_attributes | object | optional | Mailing address of location.  See [Mail Address](#wiki-mail-address) section for the columns in that table. |
| name | string | required | Name of the location |
| phones_attributes | array of objects | optional | Phone numbers for the location. See [Phones](#wiki-phones) section for the columns in that table. |
| regular_schedules_attributes | array of objects | optional | Regular hours of operation for the location. See [Regular Schedules](#wiki-regular-schedules) section for the columns in that table. |
| short_desc | string | optional | Succinct description of services provided at the location. | 
| transportation | string | optional | Public transportation options near the location |
| website | string | optional | The location's website URL. Must include "http://" or "https://" |
| virtual | boolean | required if the location does not have a physical address | Whether or not the location has a physical address. If `false`, it must have an address associated with it. The default value is `false`. |

### Accessibility
One or more of the following strings:

| String | Description |
|:-------|:------------|
| "cd" | Information on CD |
| "deaf_interpreter" | Interpreter for the deaf |
| "disabled_parking" | Disabled Parking |
| "elevator" | Elevator |
| "ramp" | Ramp |
| "restroom" | Disabled Restroom |
| "tape_braille" | Information on tape or in Braille |
| "tty" | TTY option available |
| "wheelchair" | Wheelchairs available |
| "wheelchair_van" | Wheelchair-accessible van available |

### Address
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files only if the location is not virtual | The ID of the location that the address belongs to.
| street_1 | string | required | The primary part of the Street Address |
| street_2 | string | optional | The secondary part of the Street Address, such as the Suite, Room, or Floor number |
| city | string | required | The City name |
| state | string | required | 2-letter US state abbreviation |
| postal_code | string | required | A valid postal code. Note that the API currently assumes this will be a US 5 or 9-digit ZIP code. 9-digit ZIP codes are separated with a dash, like this: 94025-9881. If you are using non-US data, you will need to replace the [postal code validation](https://github.com/codeforamerica/ohana-api/blob/master/app/validators/zip_validator.rb) with your own. |
| country_code | string | required | 2-letter [ISO 3361-1](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code |

### Contacts
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files if the contact belongs to a location | The ID of the location that the contact belongs to.
| organization_id | integer | required for CSV files if the contact belongs to an organization | The ID of the organization that the contact belongs to.
| service_id | integer | required for CSV files if the contact belongs to a service | The ID of the service that the contact belongs to.
| name | string | required | The Contact's full name |
| title | string | optional | The Contact's title |
| email | string | optional | The Contact's email address |
| department | string | optional | The department where the Contact works. |
| phones_attributes | array of objects | optional | Phone numbers for the Contact. See [Phones](#wiki-phones) section for the columns in that table. |

### Mail Address
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | optional | The ID of the location that the mail address belongs to.
| attention | string | optional | Name of person or organization receiving mail |
| street_1 | string | required | The primary part of the Street Address |
| street_2 | string | optional | The secondary part of the Street Address, such as the Suite, Room, or Floor number |
| city | string | required | The City name |
| state | string | required | 2-letter US state abbreviation |
| postal_code | string | required | A valid postal code. Note that the API currently assumes this will be a US 5 or 9-digit ZIP code. 9-digit ZIP codes are separated with a dash, like this: 94025-9881. If you are using non-US data, you will need to replace the [postal code validation](https://github.com/codeforamerica/ohana-api/blob/master/app/validators/zip_validator.rb) with your own. |
| country_code | string | required | 2-letter [ISO 3361-1](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code |

### Phones
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files if the phone is meant to be added at the location level | The ID of the location that the phone belongs to.
| contact_id | integer | required for CSV files if the phone is meant to be added at the contact level | The ID of the contact that the phone belongs to.
| organization_id | integer | required for CSV files if the phone is meant to be added at the organization level | The ID of the organization that the phone belongs to.
| service_id | integer | required for CSV files if the phone is meant to be added at the service level | The ID of the service that the phone belongs to.
| number | string | required | The 10-digit US phone number. See examples of accepted formats below. |
| vanity_number | string | optional | The 10-digit US phone number with vanity letters. For example: 703-555-HELP |
| extension | string | optional | The phone number extension. Must only contain numbers. For example: "1234" |
| department | string | optional | The department this phone number reaches. |
| number_type | string | required | Can be one of these four values: `fax`, `voice`, `hotline`, `tty`. |
| country_prefix | string | optional | The country prefix code, such as `+1` for the USA. |

#### Accepted formats for US phone numbers:

123.456.7890

123-456-7890

(123) 456-7890

(123)456-7890

1234567890

123 456-7890

## Services

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files only | The ID of the location that the service belongs to.
| program_id | integer | optional | The ID of the program that the service belongs to.
| accepted_payments | Array of Strings | optional | Methods of payment for this service, such as `['Cash', 'Credit Card', 'Medicare']`. You can define the list of all possible payment methods in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L9-19). |
| alternate_name | string | optional | Another name this Service might be known by. |
| audience | string | optional | Group of people served |
| category_ids | array of IDs | optional | Categories assigned to the service based on the Open Eligibility taxonomy. See the [Categories](#wiki-categories) section for more details. |
| contacts_attributes | array of objects | optional | Points of contact at the service. See [Contacts](#wiki-contacts) section for the columns in that table. 
| description | string | required | Description of the service provided |
| eligibility | string | optional | Requirements to receive the service |
| email | string | optional | The service's main email address. |
| fees | string | optional | Fees charged to receive the service |
| funding_sources | array of strings | optional | Source of funds used to support the service |
| how_to_apply | string | required | Description of the service's application process |
| keywords | array of strings | optional | Keywords that people might use to search for this service, but that you might not want to include in the service description (such as common misspellings). |
| languages | array of strings | optional | Languages in which this service is provided. You can define the list of all possible languages in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L56-143). |
| name | string | required | Name of the service |
| regular_schedules_attributes | array of objects | optional | Regular hours of operation for the service. See [Regular Schedules](#wiki-regular-schedules) section for the columns in that table. |
| required_documents | array of strings | optional | The documents that are required to receive this service. You can define the list of all possible documents in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L145-150). |
| service_areas | array of strings | optional | Cities and Counties served. See [Service Areas](#wiki-service-areas) section for more details. |
| status | string | required | Must be one of 'active', 'defunct', or 'inactive'. |
| wait | string | optional | Wait times associated with the service |
| website | string | optional | The service's website. Must include "http://" or "https://" |

### Categories
By default, this app uses the [Open Eligibility](http://openeligibility.org) taxonomy to assign [Categories](https://github.com/codeforamerica/ohana-api/blob/master/app/models/category.rb) to Services.

The easiest way to assign categories to a service is to use the [Ohana API Admin](https://github.com/codeforamerica/ohana-api) interface, after you've imported your data.

The [Category](https://github.com/codeforamerica/ohana-api/blob/master/app/models/category.rb) model is organized as a tree structure using the [Ancestry](https://github.com/stefankroes/ancestry) gem and consists of the following fields (in addition to the ones automatically created by the Ancestry gem):

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| oe_id | string | required | The ID from the Open Eligibility XML |
| name | string | required | The Open Eligibility Category Name |

### Service Areas
If your data includes service areas, and you want to validate your data against a list of valid service areas, add the accepted entries in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L152-172) before you populate the DB.

## Programs

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| organization_id | integer | required for CSV files only | The ID of the organization that the program belongs to.
| name | String | required | The name of the program
| alternate_name | String | optional | Another name the program might be known by.

## Regular Schedules

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files only | The ID of the location that the regular schedule belongs to.
| service_id | integer | required for CSV files only | The ID of the service that the regular schedule belongs to.
| weekday | String or Integer | required | Can be either the full English weekday name, such as "Monday", or the 3-letter abbreviated name, such as "Fri", or a String or Integer from 1 to 7, where 1 is Monday.
| opens_at | String | required | Can be the time in 24-hour format, such as "09:30", "8:00", "17:00", or in AM/PM format, such as "8am" and "5pm".

## Holiday Schedules

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | integer | required for CSV files only | The ID of the location that the regular schedule belongs to.
| service_id | integer | required for CSV files only | The ID of the service that the regular schedule belongs to.
| start_date | String | required | The date when the holiday schedule or modified operating hours start taking effect. The year must be included, in this format: `December 24, 2014`.
| end_date | String | required | The date when the holiday schedule or modified operating hours stop taking effect. The year must be included, in this format: `December 24, 2014`.
| closed | String | required | Can be either be "true" or "false". It specifies whether the location or service is closed (true) or open (false) during the specified dates.
| opens_at | String | required if `closed` is `false` | Can be the time in 24-hour format, such as "09:30", "8:00", "17:00", or in AM/PM format, such as "8am" and "5pm".
| closes_at | String | required if `closed` is `false` | Can be the time in 24-hour format, such as "09:30", "8:00", "17:00", or in AM/PM format, such as "8am" and "5pm".