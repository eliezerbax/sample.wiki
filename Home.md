using FluentValidation;
using SINOP.Application.Dtos.Request;

namespace SINOP.Application.Validators
{
    public class UpdateSeloDtoValidator: AbstractValidator<UpdateSeloDTO>
    {
        public UpdateSeloDtoValidator() 
        {
            RuleFor(x => x.Id)
                .NotEmpty().WithMessage("O campo id é requerido.");

            RuleFor(x => x.Nome)
                 .NotEmpty().WithMessage("O campo nome é requerido.");
                 

            RuleFor(selo => selo.PontuacaoInicial).GreaterThanOrEqualTo(0).WithMessage("A pontuação inicial deve ser maior ou igual a 0");
            RuleFor(selo => selo.PontuacaoInicial)
                .LessThanOrEqualTo(1000).WithMessage("A pontuação final deve ser menor ou igual a 1000");

            RuleFor(selo => selo.PontuacaoFinal).GreaterThanOrEqualTo(0).WithMessage("A pontuação inicial deve ser maior ou igual a 0");
            RuleFor(selo => selo.PontuacaoFinal)
                .LessThanOrEqualTo(1000).WithMessage("A pontuação final deve ser menor ou igual a 1000");
        }
    }
}
