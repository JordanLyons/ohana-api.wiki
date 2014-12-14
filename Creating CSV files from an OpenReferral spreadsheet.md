To import data from a OpenReferral spreadsheet it is necessary to save the content out as series of CSV files. The content of these files is described in [Populating the Postgres database from OpenReferral compliant CSV files](https://github.com/codeforamerica/ohana-api/wiki/Populating-the-Postgres-database-from-OpenReferral-compliant-CSV-files).

The Rakefile below can be used to save a set of CSV files from a spreadsheet. Note that the spreadsheet **must be copied** from the Google Spreadsheets [template](https://docs.google.com/a/codeforamerica.org/document/d/1gmNS4pBvkX4cI2wtH3Qco3uGF4LLTq1OJ0Pb_CLuxlk/edit) otherwise the tab IDs will not match.

## Steps

* Save the script below into a file called `Rakefile` in a folder.
* Run `rake ohana:csv[<link-to-Google-sheet>]`.


```ruby
require 'net/http'

url_suffix = '/export?format=csv&gid='

TABS = {
  'organisations' => '0',
  'locations' => '515769274',
  'addresses' => '487062027',
  'mail_addresses' => '778957621',
  'contacts' => '817757409',
  'phones' => '245919930',
  'services' => '1942172348',
  'programs' => '1007817140',
  'regular_schedules' => '1099615328',
  'holiday_schedules' => '1983571683',
}


namespace :ohana do
  task :csv, :remote_path do |t, args|
    doc_path = args[:remote_path].rpartition('/')[0]

    # uri = URI(args[:remote_path])
    Dir.mkdir 'csv' if not File.exist?('csv')
    TABS.each do |k, tab|
      uri = URI(doc_path + url_suffix + tab)
      data = Net::HTTP.get(uri)
      out_path = File.join Dir.pwd, 'csv', k + '.csv'
      f = File.open out_path, 'w'
      f.write data
      f.close
    end
  end
end

```