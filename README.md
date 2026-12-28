# mHealth Course Website

## Changing the Schedule
Everything is in `_data/schedule.yml`.

| Task | What to do |
|---|---|
| Set the dates | Change `first_lecture` and `reading_week`. Lectures are weekly, and reading week is added for you. |
| Move a lecture | Move its line in `order`. |
| Drop a lecture | Delete its line in `order`. Its papers stay in the file for next time. |
| Add a lecture | Add its title to `order`, and its materials or papers under the same title in `lectures`. |
| Switch a paper | Replace its `title`, `authors`, `url` and `venue`. Authors appear exactly as written, such as `Jun-Ki Min et al.` |
| Make a paper optional | Add `optional: true` to it. |
| Move a deadline | Change its lecture number in `deliverables`. Reading week doesn't count. |

Put quotes around a title that contains a colon.

If a lecture appears without its papers, check that its title is the same in `order` and `lectures`.

## Starting a New Term
1. Set `first_lecture` and `reading_week` in `_data/schedule.yml`.
2. Update `order`, the papers and the `deliverables` numbers.
3. Update the course time and location in `_includes/course_info.html`.

## Changing Other Content
- Instructor, office hours, time, and location: `_includes/course_info.html`
- Grade breakdown: the `grades` list at the top of `syllabus/index.html`
- Reading and presentation instructions: `readings/index.html`
- Project instructions: `project/index.html`
- Project datasets: `_data/datasets.yml`
- Colors: the top of `_sass/_variables.scss`

## Local Development
1. Install [Ruby](https://www.ruby-lang.org/en/documentation/installation/) and Bundler (`gem install bundler`).
2. Run `bundle install` in this folder.
3. Run `bundle exec jekyll serve` and open http://127.0.0.1:4000/mhealth-course/.

Changes pushed to `master` are published by GitHub Pages.
