In order to import your data into Ohana API, you must first prepare a set of CSV files that adhere to the [OpenReferral](https://docs.google.com/a/codeforamerica.org/document/d/1xTqNm3ShgL6vQtknMmkCNJeWapekrLxd1qpEa8WiEIk/edit?pli=1#) specification.

Below is a list of all the CSV tables you will need to prepare, along with a description of the columns in each table. We also have a Google Spreadsheets [template](https://docs.google.com/a/codeforamerica.org/spreadsheets/d/1qkysLj5MAAvaysuac_9H0hOvTAb1aJEMhUVJAECmj2c/edit?pli=1#gid=1983571683) you can use to fill in your data. If you end up using the template, make sure to delete the first row (the one containing instructions) before exporting the file, and rename the file so that it only contains the pluralized table name, all in lowercase, such as `organizations.csv`.

For each table, it is extremely important that the `id` column be sorted in ascending order, starting with 1, and with no number skips between rows.

## organizations.csv

| Column Name | Requirement | Details |
|:------------|:------------|:-----------------------|
| accreditations | optional | A list of accreditations an organization has received. Multiple entries must be comma-separated. |
| alternate_name | optional | Another name this organization might be known by. |
| date_incorporated | optional | The date this organization was incorporated. By default, the format for slash-separated dates is assumed to be in `month/day/year` format, such as `1/24/14` and `1/24/2014`. Spelled out dates are also accepted, such as `December 5, 2014`. If you wish to use the `day/month/year` format, you must first update the `date_format` option in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L174-184) to `%d/%m/`. |
| description | required | A description of what the organization does. |
| email | optional | The organization's primary email. |
| funding_sources | optional | A list of sources of funds for an organization. Multiple entries must be comma-separated. |
| legal_status | optional | The conditions an organization is operating under; e.g. non-profit, private corporation or a government organization. |
| licenses | optional | A list of licenses an organization has obtained to operate legally. Multiple entries must be comma-separated. |
| name | required | Name of the organization |
| tax_id | optional | Tax identifier, such as Federal Employer Identification Number. |
| tax_status | optional | Internal Revenue Service tax designation, such as `501(c)(3)` for tax-exempt organizations. |
| website | optional | The organization's website. The value must be a fully qualified URL that includes `http://` or `https://`, and any special characters in the URL must be correctly escaped. See http://www.w3.org/Addressing/URL/4_URI_Recommentations.html for a description of how to create fully qualified URL values. |

## locations.csv

| Column | Requirement | Details |
|:-----|:---------|:-------|
| organization_id | required | The ID of the organization that the location belongs to.
| accessibility | optional | Accessibility options available at the location. Multiple entries must be comma-separated. See the String column in the [Accessibility](#wiki-accessibility) section for accepted values. | |
| admin_emails | optional | Email addresses for the people allowed to administer the location (via the Ohana API Admin interface for example). Multiple entries must be comma-separated. |
| alternate_name | optional | Another name this location might be known by. |
| description | required | Description of services provided at the location |
| email | optional | General Email address for the location. Emails that belong to contacts should go in the `contacts.csv` table. |
| languages | optional | Languages spoken at the location. Full language names based on the ISO 639-1 standard, such as `English`, `French`, `Arabic`. Multiple entries must be comma-separated. |
| latitude | optional | The location's latitude. Must be a valid WGS 84 latitude. Note that the app automatically geocodes addresses if your data doesn't include latitude and longitude. |
| longitude | float | optional | The location's longitude. Must be a valid WGS 84 longitude. Note that the app automatically geocodes addresses if your data doesn't include latitude and longitude.
| name | required | Name of the location |
| short_desc | optional | Succinct description of services provided at the location. | 
| transportation | optional | Public transportation options near the location |
| website | optional | The location's website URL. |
| virtual | required if the location does not have a physical address | Whether or not the location has a physical address. If `false`, it must have an address associated with it. The default value is `false`. Accepted values are: `TRUE`, `FALSE`, `true`, `false`, `1`, or `0`. |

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

### addresses.csv
| Column | Format | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | | required if the location is not virtual | The ID of the location that the address belongs to.
| street_1 | | required | The primary part of the Street Address |
| street_2 | | optional | The secondary part of the Street Address, such as the Suite, Room, or Floor number |
| city | | required | The City name |
| state | The 2-letter capitalized US state abbreviation, such as `CA`. | required | |
| postal_code | | required | A valid postal code. Note that the API currently assumes this will be a US 5-digit ZIP code. If you are using non-US data, you will need to replace the [postal code validation](https://github.com/codeforamerica/ohana-api/blob/master/app/validators/zip_validator.rb) with your own. |
| country_code | | required | 2-letter [ISO 3361-1](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code, such as `US`. |

### contacts.csv
| Column | Format | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | | required if the contact belongs to a location | The ID of the location that the contact belongs to.
| organization_id | | required if the contact belongs to an organization | The ID of the organization that the contact belongs to.
| service_id | | required if the contact belongs to a service | The ID of the service that the contact belongs to.
| name | | required | The Contact's full name |
| title | | optional | The Contact's title |
| email | | optional | The Contact's email address |
| department | | optional | The department where the Contact works. |

### mail_addresses.csv
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | | required if the mail_address belongs to a location | The ID of the location that the mail address belongs to.
| attention | | optional | Name of person or organization receiving mail |
| street_1 | | required | The primary part of the Street Address |
| street_2 | | optional | The secondary part of the Street Address, such as the Suite, Room, or Floor number |
| city | | required | The City name |
| state | The 2-letter capitalized US state abbreviation, such as `CA`. | required | |
| postal_code | | required | A valid postal code. Note that the API currently assumes this will be a US 5 or 9-digit ZIP code. 9-digit ZIP codes are separated with a dash, like this: `94025-9881`. If you are using non-US data, you will need to replace the [postal code validation](https://github.com/codeforamerica/ohana-api/blob/master/app/validators/zip_validator.rb) with your own. |
| country_code | 2-letter [ISO 3361-1](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code | required |  |

### phones.csv
| Column | Format | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| location_id | | required if the phone is meant to be added at the location level | The ID of the location that the phone belongs to.
| contact_id | | required if the phone is meant to be added at the contact level | The ID of the contact that the phone belongs to.
| organization_id | | required if the phone is meant to be added at the organization level | The ID of the organization that the phone belongs to.
| service_id | | required for CSV files if the phone is meant to be added at the service level | The ID of the service that the phone belongs to.
| number | | required | The 10-digit US phone number. See examples of accepted formats below. |
| vanity_number | Example format: `703-555-HELP` | optional | The 10-digit US phone number with vanity letters.  |
| extension | Must only contain numbers. For example: `1234` | optional | The phone number extension. |
| department | | optional | The department this phone number reaches. |
| number_type | Must be one of these four values: `fax`, `voice`, `hotline`, `tty`. | required | The type that best describes the number. |
| country_prefix | Must only contain numbers, such as `1` for the USA. | optional | The country prefix code. |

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
| accepted_payments | Array of Strings | optional | Methods of payment for this service, such as `['Cash', 'Credit Card', 'Medicare']`. |
| alternate_name | string | optional | Another name this Service might be known by. |
| contacts_attributes | array of objects | optional | Points of contact at the service. See [Contacts](#wiki-contacts) section for the columns in that table. 
| description | string | required | Description of the service provided |
| eligibility | string | optional | Who is this service intended for? |
| email | string | optional | The service's main email address. |
| fees | string | optional | Fees charged to receive the service |
| funding_sources | array of strings | optional | Source of funds used to support the service |
| how_to_apply | string | required | Description of the service's application process |
| keywords | array of strings | optional | Keywords that people might use to search for this service, but that you might not want to include in the service description (such as common misspellings). |
| languages | array of strings | optional | Languages in which this service is provided. Full language names based on the ISO 639-1 standard. |
| name | string | required | Name of the service |
| regular_schedules_attributes | array of objects | optional | Regular hours of operation for the service. See [Regular Schedules](#wiki-regular-schedules) section for the columns in that table. |
| required_documents | array of strings | optional | The documents that are required to receive this service. |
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
| closes_at | String | required | Can be the time in 24-hour format, such as "09:30", "8:00", "17:00", or in AM/PM format, such as "8am" and "5pm".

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