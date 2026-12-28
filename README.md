# Lexicon

Assignments from my C# and .NET studies at Lexicon, December 2016 to April 2017. Each project used to live in its own repository. They are collected here with their full commit history.

| Project | Description | .NET version | Built with |
| --- | --- | --- | --- |
| [donjon](donjon) | Roguelike played in the console | .NET Framework 4.5.2 | Console application |
| [person-directory](person-directory) | Encapsulation: handling data about persons, including Body Mass Index | .NET Framework 4.5.2 | Console application |
| [wildlife](wildlife) | Inheritance | .NET Framework 4.5.2 | Console application |
| [user-errors](user-errors) | Polymorphism | .NET Framework 4.5.2 | Console application |
| [garage](garage) | Generics and LINQ: console application to store vehicles in a garage | .NET Framework 4.5.2 | Console application |
| [garage2](garage2) | Garage 2.0: web version of the garage, built as a group | .NET Framework 4.5.2 | ASP.NET MVC 5, Entity Framework 6 |
| [media-catalog](media-catalog) | Simple application to store media content | .NET Framework 4.5.2 | ASP.NET MVC 5, Entity Framework 6 |
| [gym-booking](gym-booking) | MVC application with Identity for booking gym classes | .NET Framework 4.5.2 | ASP.NET MVC 5, Entity Framework 6, ASP.NET Identity 2 |
| [lexicon-lms](lexicon-lms) | Final assignment: learning management system, built as a group | .NET Framework 4.5.2 | ASP.NET MVC 5, Entity Framework 6, ASP.NET Identity 2 |

Every project has its own solution file and is built separately.

## Requirements

All projects target .NET Framework 4.5.2, so they need Windows and the .NET Framework 4.5.2 targeting pack. They were created in Visual Studio 2015. The web applications also use SQL Server Express LocalDB.

.NET Framework is not cross-platform, and version 4.5.2 reached end of support in April 2022. The projects are therefore kept as they were written. I would like to bring `lexicon-lms` to modern .NET.

## History

To see the history of one project:

```sh
git log -- donjon
```

Commit hashes differ from those in the original repositories, because the files were moved into a folder per project throughout the history.
