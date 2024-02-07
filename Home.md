import { Selo } from "./selo";

export interface SeloResponse{
    inSuccess: boolean;
    message: string;
    nome:string;    
    data: Selo[];
    code: number;
}