public async Task<Response<int>> CreateSeloAsync(CreateSeloDTO seloDTO)
{
    var validationResult = await _seloCreateRequestValidator.ValidateAsync(seloDTO);

    if (!validationResult.IsValid)
    {
        var errorMessage = validationResult.Errors?.Select(x => x.ErrorMessage);
        return ResponseService.Failure<int>(errorMessage.Select(x => x.));
    }

    var seloExist = await _seloRepository.GetFirstByFilterAsync(x => x.Nome == seloDTO.Nome);

    if (seloExist != null)
        return ResponseService.Sucess<int>("Selo já existe", seloExist.Id);

    var selo = _mapper.Map<Selo>(seloExist);

    if(selo.PontuacaoInicial >= 1 && selo.PontuacaoFinal <= 300)
    {
        selo.TipoSelo = Domain.Enums.EnumTipoSelo.Bronze;
    }
    if (selo.PontuacaoInicial >= 301 && selo.PontuacaoFinal <= 800)
    {
        selo.TipoSelo = Domain.Enums.EnumTipoSelo.Prata;
    }
    if (selo.PontuacaoInicial >= 801 && selo.PontuacaoFinal <= 1000)
    {
        selo.TipoSelo = Domain.Enums.EnumTipoSelo.Ouro;
    }


    await _seloRepository.AddAsync(selo);

    return ResponseService.Sucess("Selo criado com sucesso.", selo.Id);
}