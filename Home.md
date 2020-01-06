When running ansible manually, the nginx role runs before the drupal role, and thus before the drupal vars are sourced.

We need to see if this is true when running from the template.
