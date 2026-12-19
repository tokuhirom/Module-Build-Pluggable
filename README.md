# NAME

Module::Build::Pluggable - Module::Build meets plugins

# SYNOPSIS

    use Module::Build::Pluggable (
        'Repository',
        'ReadmeMarkdownFromPod',
        'PPPort',
    );

    my $builder = Module::Build::Pluggable->new(
        ... # normal M::B args
    );
    $builder->create_build_script();

# DESCRIPTION

Module::Build::Pluggable adds pluggability for Module::Build.

# PLUGIN NAMES

A plugin name without a prefix is expanded to `Module::Build::Pluggable::$name`,
and the plugin is added to `configure_requires` and `build_requires` of your
distribution, so that users can install it before running `Build.PL`.

If you prefix the name with `+`, it is used as a full package name, and it is
__not__ added to `configure_requires` and `build_requires`. Use this for a
plugin that is bundled with your distribution (e.g. in `inc/`):

    use lib 'inc';
    use Module::Build::Pluggable (
        'Repository',          # Module::Build::Pluggable::Repository
        '+My::Build::Plugin',  # inc/My/Build/Plugin.pm, not added to requires
    );

# HOW CAN I WRITE MY OWN PLUGIN?

Module::Build::Pluggable call __HOOK\_prepare__ on preparing arguments for `Module::Build->new`, __HOOK\_configure__ on configuration step, and __HOOK\_build__ on build step.

That's all.

And if you want a help, you can use [Module::Build::Pluggable::Base](http://search.cpan.org/perldoc?Module::Build::Pluggable::Base) as base class.

# AUTHOR

Tokuhiro Matsuno <tokuhirom AAJKLFJEF@ GMAIL COM>

# SEE ALSO

This module built on [Module::Build](http://search.cpan.org/perldoc?Module::Build).

# LICENSE

Copyright (C) Tokuhiro Matsuno

This library is free software; you can redistribute it and/or modify
it under the same terms as Perl itself.
