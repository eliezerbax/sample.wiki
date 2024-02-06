using FluentValidation;

public class SeloValidator : AbstractValidator<Selo>
{
    public SeloValidator()
    {
        RuleFor(selo => selo.PontuacaoInicial)
            .GreaterThanOrEqualTo(0).WithMessage("A pontuação inicial deve ser maior ou igual a 0");

        RuleFor(selo => selo.PontuacaoFinal)
            .LessThanOrEqualTo(1000).WithMessage("A pontuação final deve ser menor ou igual a 1000");

        When(selo => selo.TipoSelo == EnumTipoSelo.Bronze, () =>
        {
            RuleFor(selo => selo.PontuacaoInicial)
                .GreaterThanOrEqualTo(0).WithMessage("Para Bronze, a pontuação inicial deve ser no mínimo 0")
                .LessThanOrEqualTo(300).WithMessage("Para Bronze, a pontuação inicial deve ser no máximo 300");

            RuleFor(selo => selo.PontuacaoFinal)
                .GreaterThanOrEqualTo(0).WithMessage("Para Bronze, a pontuação final deve ser no mínimo 0")
                .LessThanOrEqualTo(300).WithMessage("Para Bronze, a pontuação final deve ser no máximo 300");
        });

        When(selo => selo.TipoSelo == EnumTipoSelo.Prata, () =>
        {
            RuleFor(selo => selo.PontuacaoInicial)
                .GreaterThanOrEqualTo(301).WithMessage("Para Prata, a pontuação inicial deve ser no mínimo 301")
                .LessThanOrEqualTo(800).WithMessage("Para Prata, a pontuação inicial deve ser no máximo 800");

            RuleFor(selo => selo.PontuacaoFinal)
                .GreaterThanOrEqualTo(301).WithMessage("Para Prata, a pontuação final deve ser no mínimo 301")
                .LessThanOrEqualTo(800).WithMessage("Para Prata, a pontuação final deve ser no máximo 800");
        });

        When(selo => selo.TipoSelo == EnumTipoSelo.Ouro, () =>
        {
            RuleFor(selo => selo.PontuacaoInicial)
                .GreaterThanOrEqualTo(801).WithMessage("Para Ouro, a pontuação inicial deve ser no mínimo 801")
                .LessThanOrEqualTo(1000).WithMessage("Para Ouro, a pontuação inicial deve ser no máximo 1000");

            RuleFor(selo => selo.PontuacaoFinal)
                .GreaterThanOrEqualTo(801).WithMessage("Para Ouro, a pontuação final deve ser no mínimo 801")
                .LessThanOrEqualTo(1000).WithMessage("Para Ouro, a pontuação final deve ser no máximo 1000");
        });
    }
}
