<p>If when you run bundler you get and error saying "TypeError: superclass mismatch for class Command", this is due to the problem explained in this link <a href="https://bugs.launchpad.net/ubuntu/+source/ruby-thor/+bug/1885424">https://bugs.launchpad.net/ubuntu/+source/ruby-thor/+bug/1885424</a>
    </p>
<p>This happens for the Ubuntu and Debian distributions.The problem is in their fork of bundler not in the original upstream version at <a href="https://github.com/rubygems/rubygems">https://github.com/rubygems/rubygems</a></p>
<p>The involved files installed in your system are:</p>
<p>/usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendored_molinillo.rb</p>
<p>/usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendored_thor.rb</p>
    <p>
      <br/>
    </p>
    <p>the following changes on the files had broken their magic...</p>
    <p>-----------------------------------------------------------------------------</p>
    <p>--- a/lib/bundler/vendored_molinillo.rb</p>
    <p>+++ b/lib/bundler/vendored_molinillo.rb</p>
    <p>@@ -1,4 +1,4 @@</p>
    <p> # frozen_string_literal: true</p>
    <p>
      <br/>
    </p>
    <p> module Bundler; end</p>
    <p>-require_relative "vendor/molinillo/lib/molinillo"</p>
    <p>+require "molinillo"</p>
    <p>
      <br/>
    </p>
    <p>-----------------------------------------------------------------------------</p>
    <p>--- a/lib/bundler/vendored_thor.rb</p>
    <p>+++ b/lib/bundler/vendored_thor.rb</p>
    <p>@@ -2,7 +2,7 @@</p>
    <p>
      <br/>
    </p>
    <p> module Bundler</p>
    <p>   def self.require_thor_actions</p>
    <p>- require_relative "vendor/thor/lib/thor/actions"</p>
    <p>+ require "thor/actions"</p>
    <p>   end</p>
    <p> end</p>
    <p>-require_relative "vendor/thor/lib/thor"</p>
    <p>+require "thor"</p>
    <p>-----------------------------------------------------------------------------</p>
    <p>
      <br/>
    </p>
    <p>you can revert the changes or copy the files from the upstream master branch <a href="https://github.com/rubygems/rubygems">https://github.com/rubygems/rubygems</a>
    </p>
    <p>Once the modifications done, the files will refer to the relative /vendor/molinillo and /vendor/thor directories that were removed in the fork of Ubuntu/Debian so you need to copy both directories from the upstream into </p>
<p>/usr/share/rubygems-integration/all/gems/bundler-2.1.4/lib/bundler/vendor</p>
<p>You can now run bundler with its magic restored :) </p>