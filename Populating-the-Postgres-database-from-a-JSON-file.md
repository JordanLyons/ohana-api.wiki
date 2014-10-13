Currently, the DB is populated by importing the data from a JSON file via a [rake task](https://github.com/codeforamerica/ohana-api/blob/master/lib/tasks/setup_db.rake).

**Note that our goal is to replace this JSON-based import script with one that accepts Open Referral-compliant CSV files. We are currently working towards that goal. See [issue #243](https://github.com/codeforamerica/ohana-api/issues/243) for more details.**

The import script expects the .json file to contain one JSON object per line, without any commas or spaces in between the lines. Each JSON object represents one organization, and all of its locations, and all of the services available at each location. Take a look at [sample_data.json](https://github.com/codeforamerica/ohana-api/blob/master/data/sample_data.json) for a working example.

At the end of this page is an example Organization hash taken from sample_data.json.

If you had previously created a JSON file for importing to the MongoDB database, you can still use that same file, with a few minor changes:

* Rename `locs` to `locations`
* Rename `address` to `address_attributes`
* Rename `contacts` to `contacts_attributes`
* Rename `mail_address` to `mail_address_attributes`
* Rename `phones` to `phones_attributes`
* Rename `servs` to `services_attributes`

Below are all the tables and fields/columns that are currently supported, based on the San Mateo County data that we originally developed this project around. If you have necessary fields in your City's or County's data in addition to the ones below, please suggest that they be added to the [OpenReferral](https://github.com/codeforamerica/OpenReferral) spec.

## Organization

| Name | Type | Requirement | Details |
|:-----|:-----|:---------|:-------|
| alternate_name | String | optional | Another name this organization might be known by. |
| date_incorporated | Date | optional | The date this organization was incorporated. |
| description | String | required | A description of what the organization does. |
| email | String | optional | The organization's primary email. |
| legal_status | String | optional | The conditions an organization is operating under; e.g. non-profit, private corporation or a government organization. |
| name | String | required | Name of the organization |
| tax_id | String | optional | Tax identifier, such as Federal Employer Identification Number. |
| tax_status | String | optional | Internal Revenue Service tax designation, such as `501(c)(3)` for tax-exempt organizations. |
| website | String | optional | The organization's website |


## Location

| Name | Type | Requirement | Details |
|:-----|:-----|:---------|:-------|
| accessibility | array of strings | optional | Accessibility options available at the location. See [Accessibility](#wiki-accessibility) section for accepted values. |
| address_attributes | object | required unless the location is marked as virtual | Physical address of location. See [Address](#wiki-address) section for the columns in that table. |
| admin_emails | array of strings | optional | Email address for a person allowed to administer the location (via the Ohana API Admin interface for example). |
| alternate_name | String | optional | Another name this location might be known by. |
| contacts_attributes | array of objects | optional | Points of contact at the location. See [Contacts](#wiki-contacts) section for the columns in that table. |
| latitude | float | optional | Latitude portion of the location's coordinates. Note that the app automatically geocodes addresses if the data doesn't include coordinates |
| longitude | float | optional | Longitude portion of the location's coordinates. Note that the app automatically geocodes addresses if the data doesn't include coordinates |
| description | string | required | Description of services provided at the location |
| emails | array of strings | optional | General Email addresses for location. Emails that belong to contacts should go in the Contact object. |
| hours | string | optional | Hours of operation for the location |
| languages | array of strings | optional | Languages spoken at the location |
| mail_address_attributes | object | optional | Mailing address of location.  See [Mail Address](#wiki-mail-address) section for the columns in that table. |
| name | string | required | Name of the location |
| phones_attributes | array of objects | optional | Phone numbers for the location. See [Phones](#wiki-phones) section for the columns in that table. |
| short_desc | string | optional | Succinct description of services provided at the location. | 
| transportation | string | optional | Public transportation options near the location |
| urls | array of strings | optional | The location's website URLs. Must include "http://" or "https://" |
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
| street_1 | string | required | The primary part of the Street Address |
| street_2 | string | optional | The secondary part of the Street Address, such as the Suite, Room, or Floor number |
| city | string | required | The City name |
| state | string | required | 2-letter US state abbreviation |
| postal_code | string | required | A valid postal code. Note that the API currently assumes this will be a US 5 or 9-digit ZIP code. 9-digit ZIP codes are separated with a dash, like this: 94025-9881. If you are using non-US data, you will need to replace the [postal code validation](https://github.com/codeforamerica/ohana-api/blob/master/app/validators/zip_validator.rb) with your own. |
| country_code | string | required | 2-letter [ISO 3361-1](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code |

### Contacts
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| name | string | required | The Contact's full name |
| title | string | optional | The Contact's title |
| email | string | optional | The Contact's email address |
| department | string | optional | The department where the Contact works. |

### Mail Address
| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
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
| number | string | required | The 10-digit US phone number. See examples of accepted formats below. |
| vanity_number | string | optional | The 10-digit US phone number with vanity letters. For example: 703-555-HELP |
| extension | string | optional | The phone number extension. For example: "x1234" |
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
| audience | string | optional | Group of people served |
| categories | array of objects | optional | Categories assigned to the service based on the Open Eligibility taxonomy. See the [Categories](#wiki-categories) section for more details. |
| description | string | optional | Description of the service provided |
| eligibility | string | optional | Requirements to receive the service |
| fees | string | optional | Fees charged to receive the service |
| funding_sources | array of strings | optional | Source of funds used to support the service |
| keywords | array of strings | optional | Keywords that define this service for search purposes |
| how_to_apply | string | optional | Description of how to apply to receive the service |
| name | string | optional | Name of the service |
| service_areas | array of strings | optional | Cities and Counties served. See [Service Areas](#wiki-service-areas) section for more details. |
| short_desc | string | optional | Succinct description of the service provided. 200 characters maximum. | 
| urls | array of strings | optional | The service's website URLs. Must include "http://" or "https://"
| wait | string | optional | Wait times associated with the service |

### Categories
By default, this app uses the [Open Eligibility](http://openeligibility.org) taxonomy to assign [Categories](https://github.com/codeforamerica/ohana-api/blob/master/app/models/category.rb) to Services.

The easiest way to assign categories to a service is to use the [Ohana API Admin](https://github.com/codeforamerica/ohana-api-admin/) interface, after you've imported your data.

The [Category](https://github.com/codeforamerica/ohana-api/blob/master/app/models/category.rb) model is organized as a tree structure using the [Ancestry](https://github.com/stefankroes/ancestry) gem and consists of the following fields (in addition to the ones automatically created by the Ancestry gem):

| Name | Type | Requirement | Detail |
|:-----|:-----|:---------|:-------|
| oe_id | string | required | The ID from the Open Eligibility XML |
| name | string | required | The Open Eligibility Category Name |

### Service Areas
If your data includes service areas, and you want to validate your data against a list of valid service areas, add the accepted entries in [settings.yml](https://github.com/codeforamerica/ohana-api/blob/master/config/settings.yml#L48-58) before you populate the DB.

## Example
Example JSON object that represents one organization, along with all of its locations, and all the services for each location:

```json
{
  "name": "Peninsula Family Service",
  "locations": [
    {
      "name": "Fair Oaks Adult Activity Center",
      "contacts_attributes": [
        {
          "name": "Susan Houston",
          "title": "Director of Older Adult Services"
        },
        {
          "name": " Christina Gonzalez",
          "title": "Center Director"
        }
      ],
      "description": "A walk-in center for older adults that provides social services, wellness, recreational, educational and creative activities including arts and crafts, computer classes and gardening classes. Coffee and healthy breakfasts are available daily. A hot lunch is served Tuesday-Friday for persons age 60 or over and spouse.        Provides case management (including in-home assessments) and bilingual information and referral about community services to persons age 60 or over on questions of housing, employment, household help, recreation and social activities, home delivered meals, health and counseling services and services to shut-ins. Health insurance and legal counseling is available by appointment. Lectures on a variety of health and fitness topics are held monthly in both English and Spanish.  Provides a variety of physical fitness opportunities, including a garden club, yoga, tai chi, soul line dance and aerobics classes geared toward older adults. Also provides free monthly blood pressure screenings, quarterly blood glucose monitoring and health screenings by a visiting nurse. Offers a Brown Bag Program in which low-income seniors can receive a bag of groceries each week for a membership fee of $10 a year. Offers Spanish lessons. Formerly known as Peninsula Family Service, Fair Oaks Intergenerational Center. Formerly known as the Fair Oaks Senior Center. Formerly known as Family Service Agency of San Mateo County, Fair Oaks Intergenerational Center.",
      "short_desc": "A multipurpose senior citizens' center serving the Redwood City area.",
      "address_attributes": {
        "street": "2600 Middlefield Road",
        "city": "Redwood City",
        "state": "CA",
        "zip": "94063"
      },
      "mail_address_attributes": {
        "attention": "Fair Oaks Intergenerational Center",
        "street": "2600 Middlefield Road",
        "city": "Redwood City",
        "state": "CA",
        "zip": "94063"
      },
      "hours": "Monday-Friday, 9-5",
      "transportation": "SAMTRANS stops in front.",
      "accessibility": [
        "ramp",
        "restroom",
        "disabled_parking",
        "wheelchair"
      ],
      "languages": [
        "Filipino (Tagalog)",
        "Spanish"
      ],
      "emails": [
        "cgonzalez@peninsulafamilyservice.org"
      ],
      "faxes_attributes": [
        {
          "number": "650 701-0856"
        }
      ],
      "phones_attributes": [
        {
          "number": "650 780-7525",
          "hours": "(Monday-Friday, 8:30-5)"
        }
      ],
      "urls": [
        "http://www.peninsulafamilyservice.org"
      ],
      "services_attributes": [
        {
          "audience": "Older adults age 55 or over, ethnic minorities and low-income persons",
          "eligibility": "Age 55 or over for most programs, age 60 or over for lunch program",
          "fees": "$2.50 suggested donation for lunch for age 60 or over, donations for other services appreciated. Cash and checks accepted.",
          "how_to_apply": "Walk in or apply by phone.",
          "service_areas": [
            "Redwood City"
          ],
          "keywords": [
            "ADULT PROTECTION AND CARE SERVICES",
            "Meal Sites/Home-delivered Mea",
            "COMMUNITY SERVICES",
            "Group Support",
            "Information and Referral",
            "EDUCATION SERVICES",
            "English Language",
            "RECREATION/LEISURE SERVICES",
            "Arts and Crafts",
            "Sports/Games/Exercise",
            "Brown Bag Food Programs",
            "Congregate Meals/Nutrition Sites",
            "Senior Centers",
            "Older Adults"
          ],
          "wait": "No wait.",
          "funding_sources": [
            "City",
            "County",
            "Donations",
            "Fees",
            "Fundraising"
          ]
        }
      ]
    },
    {
      "name": "Second Career Employment Program",
      "contacts_attributes": [
        {
          "name": "Brenda Brown",
          "title": "Director, Second Career Services"
        }
      ],
      "description": "Provides training and job placement to eligible people age 55 or over who meet certain income qualifications. An income of 125% of poverty level or less is required for subsidized employment and training. (No income requirements for job matchup program.) If a person seems likely to be qualified after a preliminary phone call or visit, he or she must complete an application at this office. Staff will locate appropriate placements for applicants, provide orientation and on-the-job training and assist with finding a job outside the program. Any county resident, regardless of income, age 55 or over has access to the program, job developers and the job bank. Also provides referrals to classroom training. Formerly known as Family Service Agency of San Mateo County, Senior Employment Services.",
      "short_desc": "Provides training and job placement to eligible persons age 55 or over. All persons age 55 or over have access to information in the program's job bank.",
      "address_attributes": {
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "mail_address_attributes": {
        "attention": "PFS Second Career Services",
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "hours": "Monday-Friday, 9-5",
      "transportation": "SAMTRANS stops within 1 block, CALTRAIN stops within 6 blocks.",
      "accessibility": [
        "wheelchair"
      ],
      "languages": [
        "Chinese (Mandarin)",
        "Filipino (Tagalog)",
        "Italian",
        "Spanish"
      ],
      "emails": [
        "bbrown@peninsulafamilyservice.org"
      ],
      "faxes_attributes": [
        {
          "number": "650 403-4302"
        }
      ],
      "phones_attributes": [
        {
          "number": "650 403-4300",
          "department": " Ext. 4385",
          "hours": "(Monday-Friday, 9-5)"
        }
      ],
      "urls": [
        "http://www.peninsulafamilyservice.org"
      ],
      "services_attributes": [
        {
          "audience": "Residents of San Mateo County age 55 or over",
          "eligibility": "Age 55 or over, county resident and willing and able to work. Income requirements vary according to program",
          "fees": "None. Donations requested of clients who can afford it.",
          "how_to_apply": "Apply by phone for an appointment.",
          "service_areas": [
            "San Mateo County"
          ],
          "keywords": [
            "EMPLOYMENT/TRAINING SERVICES",
            "Job Development",
            "Job Information/Placement/Referral",
            "Job Training",
            "Job Training Formats",
            "Job Search/Placement",
            "Older Adults"
          ],
          "wait": "Varies.",
          "funding_sources": [
            "County",
            "Federal",
            "State"
          ]
        }
      ]
    },
    {
      "name": "Senior Peer Counseling",
      "contacts_attributes": [
        {
          "name": "Howard Lader, LCSW",
          "title": "Manager, Senior Peer Counseling"
        }
      ],
      "description": "Offers supportive counseling services to San Mateo County residents age 55 or over. Volunteer counselors are selected and professionally trained to help their peers face the challenges and concerns of growing older.  Training provides topics that include understanding depression, cultural competence, sexuality, community resources, and other subjects that are relevant to working with older adults. After completion of training, weekly supervision groups are provided for the volunteer senior peer counselors, as well as quarterly in-service training seminars. Peer counseling services are provided in English, Spanish, Chinese (Cantonese and Mandarin), Tagalog, and to the lesbian, gay, bisexual, transgender older adult community. Formerly known as Family Service Agency of San Mateo County, Senior Peer Counseling.",
      "short_desc": "Offers supportive counseling services to older persons.",
      "address_attributes": {
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94403"
      },
      "mail_address_attributes": {
        "attention": "PFS Senior Peer Counseling",
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94403"
      },
      "hours": "Any time that is convenient for the client and peer counselor",
      "transportation": "Service is provided in person's home or at a mutually agreed upon location.",
      "accessibility": [],
      "languages": [
        "Chinese (Cantonese)",
        "Chinese (Mandarin)",
        "Filipino (Tagalog)",
        "Spanish"
      ],
      "emails": null,
      "faxes_attributes": [
        {
          "number": "650 403-4303"
        }
      ],
      "phones_attributes": [
        {
          "number": "650 403-4300",
          "department": "English"
        }
      ],
      "urls": null,
      "services_attributes": [
        {
          "audience": "Older adults age 55 or over who can benefit from counseling",
          "eligibility": "Resident of San Mateo County age 55 or over",
          "fees": "None.",
          "how_to_apply": "Phone for information (403-4300 Ext. 4322).",
          "service_areas": [
            "San Mateo County"
          ],
          "keywords": [
            "Geriatric Counseling",
            "Older Adults",
            "Gay, Lesbian, Bisexual, Transgender Individuals"
          ],
          "wait": "Varies.",
          "funding_sources": [
            "County",
            "Donations",
            "Grants"
          ]
        }
      ]
    },
    {
      "name": "Family Visitation Center",
      "contacts_attributes": [
        {
          "name": "Kimberly Pesavento",
          "title": "Director of Visitation"
        }
      ],
      "description": "Provides supervised visitation services and a neutral site for parents to carry out supervised exchanges of children in a safe manner. Therapeutic visitation and other counseling services available. Kids in the Middle is an education class for separating or divorcing parents. The goal is to enable parents to focus on their children's needs while the family is going through separation, divorce or other transition. The class explores the psychological aspects of divorce and its impact on children, builds effective communication techniques and points out areas in which outside help may be indicated. The fee is $50 for working parents, $15 for unemployed people. Classes are scheduled on Saturdays and Sundays and held at various sites throughout the county. Call 650-403-4300 ext. 4500 to register. Formerly known as Family Service Agency of San Mateo County, Family Visitation Center.",
      "short_desc": "Provides supervised visitation services and a neutral site for parents in extremely hostile divorces to carry out supervised exchanges of children.",
      "address_attributes": {
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "mail_address_attributes": {
        "attention": "PFS Family Visitation Center",
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "hours": "Monday, 10-6; Tuesday-Friday, 10-8; Saturday, Sunday, 9:30-5:30",
      "transportation": "SAMTRANS stops within 1 block, CALTRAIN stops within 4 blocks.",
      "accessibility": [
        "wheelchair"
      ],
      "languages": [
        "Spanish"
      ],
      "emails": [
        "kpesavento@peninsulafamilyservice.org"
      ],
      "faxes_attributes": [
        {
          "number": "650 403-4303"
        }
      ],
      "phones_attributes": [
        {
          "number": "650 403-4300",
          "extension": "4500",
          "hours": "(Tuesday, Wednesday, 10-6; Thursday, Friday, 10-8; Saturday, Sunday, 9:30-5:30)"
        }
      ],
      "urls": [
        "http://www.peninsulafamilyservice.org"
      ],
      "services_attributes": [
        {
          "audience": "Parents, children, families with problems of custody disputes, domestic violence or substance abuse, families going through a separation or divorce",
          "eligibility": "None",
          "fees": "Vary according to income ($5-$90). Cash, checks and credit cards accepted.",
          "how_to_apply": "Apply by phone.",
          "service_areas": [
            "San Mateo County"
          ],
          "keywords": [
            "INDIVIDUAL AND FAMILY DEVELOPMENT SERVICES",
            "Growth and Adjustment",
            "LEGAL AND CRIMINAL JUSTICE SERVICES",
            "Mediation",
            "Parental Visitation Monitoring",
            "Divorce Counseling",
            "Youth"
          ],
          "wait": "No wait.",
          "funding_sources": [
            "County",
            "Donations",
            "Grants"
          ]
        }
      ]
    },
    {
      "name": "Economic Self - Sufficiency Program",
      "contacts_attributes": [
        {
          "name": "Joe Bloom",
          "title": "Financial Empowerment Programs Program Director"
        }
      ],
      "description": "Provides fixed 8% short term loans to eligible applicants for the purchase of a reliable, used autmobile. Loans are up to $6,000 over 2 1/2 years (30 months). Funds must go towards the entire purchase of the automobile. Peninsula Family Service originates loans and collaborates with commercial partner banks to service the loans, helping clients build credit histories. Formerly known as Family Service Agency of San Mateo County, Ways to Work Family Loan Program.",
      "short_desc": "Makes small loans to working families.",
      "address_attributes": {
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "mail_address_attributes": {
        "attention": "Economic Self - Sufficiency Program",
        "street": "24 Second Avenue",
        "city": "San Mateo",
        "state": "CA",
        "zip": "94401"
      },
      "hours": null,
      "transportation": "SAMTRANS stops within 1 block. CALTRAIN stops within 6 blocks.",
      "accessibility": [
        "wheelchair"
      ],
      "languages": [
        "Hindi",
        "Spanish"
      ],
      "emails": [
        "waystowork@peninsulafamilyservice.org"
      ],
      "faxes_attributes": [
        {
          "number": "650 403-4303"
        }
      ],
      "phones_attributes": [
        {
          "number": "650 403-4300",
          "extension": "4100"
        }
      ],
      "urls": [
        "http://www.peninsulafamilyservice.org"
      ],
      "services_attributes": [
        {
          "audience": "Target group: Low-income working families with children transitioning from welfare to work and poor or who do not have access to conventional credit",
          "eligibility": "Eligibility: Low-income family with legal custody of a minor child or an involved parent of a dependent minor child. Must reside and/or work in San Mateo County. Must be working and have verifiable income and ability to pay off loan. No bankruptcies in the past two years and unable to qualify for other funding sources. Loans approved by loan committee.",
          "fees": "$60 application fee. Cash or checks accepted.",
          "how_to_apply": "Phone for information.",
          "service_areas": [
            "San Mateo County"
          ],
          "keywords": [
            "COMMUNITY SERVICES",
            "Speakers",
            "Automobile Loans"
          ],
          "wait": null,
          "funding_sources": [
            "County",
            "Grants",
            "State"
          ]
        }
      ]
    }
  ]
}
```